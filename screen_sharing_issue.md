# リモートデスクトップ（RDP / ポート3389）接続トラブルの原因と解決策
※Geminiに投げて制作したのでどこまで正しいかは不明。でも大体はこんな流れです。

## 発生した問題
1. 正しいユーザー名・パスワードを入力してもログオンできない
2. 「リモートログイン」を OFF にすると、Windows のリモートデスクトップから `3389` 番ポートへ接続できなくなる

---

## 原因まとめ

### 1. ログオンできなかった原因
* **RDP 資格情報の不一致・再設定漏れ**
  * GNOME Remote Desktop 側の RDP 認証情報（`grdctl rdp set-credentials`）が Ubuntu 本体のログインとずれていた（または再設定が必要だった）ため、認証が通らなかった。
* **`xrdp` とのポート競合**
  * 追加導入されていた `xrdp` が有効・残留しており、ポート `3389` の取り合い・起動失敗（`g_tcp_bind(7, 3389) failed`）が発生していた。
* **セッション／権限側の詰まり**
  * `Timeout was reached` や Polkit 権限ダイアログのキャンセル（`org.gnome.controlcenter.remote-session-helper`）により、セッション起動や設定反映が不安定になっていた。

### 2. リモートログインを OFF にすると `3389` に入れなくなった原因
* **ポート交渉（`Negotiate port: yes`）による別ポート退避**
  * ユーザー側の `gnome-remote-desktop`（デスクトップ共有）が `3389` 番を掴み損ね、`3390` 番ポート（`*:3390`）で待ち受け状態になっていた。
* **リモートログイン（システム側）への依存**
  * システム側のリモートログイン（ハンドオーバー）を停止したことで `3389` 番の待ち受けが外れ、Windows 側の `localhost:3389` から到達できなくなった。

---

## 解決手順と使用コマンド

> [!NOTE]
> パスワードを含むコマンドを実行した場合は、コマンド履歴（`history`）から該当行を削除してください。

### 1. 状態・ポート・ログの確認【操作するPC：Ubuntu】
```bash
# サービス状態・3389番ポートの待受・セッション確認
systemctl --user status gnome-remote-desktop.service
systemctl status xrdp --no-pager
ss -tlnp | grep 3389
loginctl list-sessions

# 詳細ログ・メディア基盤（PipeWire）・grdctl設定の確認
journalctl --user -u gnome-remote-desktop.service -n 50 --no-pager
systemctl --user status pipewire pipewire-pulse wireplumber --no-pager
journalctl --user -b -n 100 --no-pager | grep -iE "remote-desktop|mutter|pipewire|screencast|error|fail"
grdctl status
ss -tlnp | grep -E "3389|gnome-remote"
journalctl --user -u gnome-remote-desktop.service -n 20 --no-pager
```

### 2. 競合する `xrdp` の停止と RDP 資格情報の再設定【操作するPC：Ubuntu】
```bash
# xrdp の停止・無効化
sudo systemctl stop xrdp xrdp-sesman
sudo systemctl disable xrdp xrdp-sesman

# GNOME Remote Desktop の認証情報再設定と再起動
grdctl rdp set-credentials <ユーザー名> <パスワード>
systemctl --user restart gnome-remote-desktop.service
systemctl --user is-active gnome-remote-desktop.service
```

### 3. コマンド履歴からパスワードを削除【操作するPC：Ubuntu】
```bash
history -d $(history 1 | awk '{print $1}')
history | grep -i grdctl
history -d 649
history -d 651
grep -n "set-credentials" ~/.bash_history
```

### 4. `3389` 番ポートの固定【操作するPC：Ubuntu】
```bash
grdctl rdp set-port 3389
systemctl --user restart gnome-remote-desktop.service
ss -tlnp | grep 3389
```

### 5. SSH ポートフォワードで接続【操作するPC：Windows】
```powershell
ssh -L 3389:localhost:3389 roboworks@100.109.100.29
```

---

## 再発防止のポイント

| 項目 | 設定・確認内容 |
| :--- | :--- |
| **デスクトップ共有 / リモートログイン** | 既存の画面をそのまま映す場合は **「デスクトップ共有」のみ ON**、**「リモートログイン」は OFF** にする |
| **待ち受けポート** | `ss -tlnp \| grep 3389` で `gnome-remote-desktop` が `*:3389` を `LISTEN` していることを確認する |
| **パスワード変更以外の切り分け** | 資格情報キャッシュ削除（`cmdkey /delete:TERMSRV/localhost`）、サービス再起動、GUI 設定画面での再保存でも復旧可能 |

> [!WARNING]
> 「リモートログイン」側で接続した際に表示される **「セッションは既に実行中です」** のダイアログでは、作業中のプロセスがすべて終了するため **「強制停止」は押さず「キャンセル」** を選択してください。
