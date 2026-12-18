# 困ったときのチェックリスト

| 症状 | 最初に試すこと |
| --- | --- |
| Ubuntuが見つからない | 講師に相談。先にWindows上で作業フォルダを作り、HTMLの実習へ進む |
| gh が見つからない | [公式のDebian手順](https://github.com/cli/cli/blob/trunk/docs/install_linux.md#debian) をUbuntuで実行。sudoのパスワードは入力しても表示されない |
| Repository not found | ブラウザで招待を承認し、講座ページが見えるか確認。gh auth status のアカウントと比較 |
| destination path ... already exists | 再Cloneせず、既存フォルダを講師と確認。削除しない |
| explorer.exe が使えない | Windowsのエクスプローラーから「Linux」→ Ubuntu → home → 自分のユーザー名 → projects と進む |
| 文字が化ける・HTMLが文字のまま表示される | UTF-8で保存し、拡張子を表示して index.html.txt になっていないか確認 |
| 更新しても変わらない | 保存後、アドレス欄の番号とエディタの保存先を照合。サンプルを開いていないか確認 |
| エラーの意味が分からない | Consoleの最初のエラーと行番号を確認。該当行と見本を比べ、講師に相談。認証情報は見せない |

## Cloneが間に合わないとき

講師から教材ZIPを受け取り、展開後に自分の番号で演習します。ZIPにはGit履歴がありません。認証が直ったら別の場所にCloneし、自分の index.html だけを正しい番号の作業場所に移します。

## もっと知りたいとき

- [MDN ｜ HTML入門](https://developer.mozilla.org/ja/docs/Learn_web_development/Core/Structuring_content/Basic_HTML_syntax)
- [Chrome DevTools](https://developer.chrome.com/docs/devtools?hl=ja)
- [Gitの基本](https://git-scm.com/book/ja/v2)
- [GitHub CLI](https://cli.github.com/)

ファイルを直接開くと file://、自分のPCでサーバーを動かしてアクセスすると http://localhost:ポート番号/ などになります。保存機能の回では起動方法による違いも確認します。

[講座トップ](../README.md)
