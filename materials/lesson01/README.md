# 第1回 ｜ Webアプリ開発入門・環境構築

**今日のゴール**　自分のPCでHTMLを作り、保存した変更とブラウザだけの変更を見分けられるようになること。コマンドは覚えなくて大丈夫です。

## 1　Webの仕組みをつかむ（0〜15分）

「今日やることを見たい」が要件です。見出しと説明を表示する仕様を決め、配置を設計し、コードを書き、意図どおりに見えるかテストします。公開後も、使いながら改善します。

Webサイトで情報を読み、Webアプリではタスクを追加するなど操作もできます。ブラウザは通常、URLをもとにサーバーへHTTPで要求し、返されたファイルを読みます。画面の構造をHTML、見た目をCSS、動きをJavaScriptが担当します。今日は手元のHTMLを直接開くので、サーバーは不要です。

## 2　作業場所を作る（15〜40分）

Windowsでは [Antigravity IDE](https://antigravity.google/download/) または使い慣れたエディタとChromeを起動します。自分で入力する練習中はAI補完を必要に応じてオフにします。

スタートメニューから既存の **Ubuntu** を開き、以下を1行ずつ実行します。Mac・Linuxの人はターミナルを使います。

```bash
pwd
mkdir -p ~/projects
cd ~/projects
ls
```

`pwd` は現在地、`mkdir` はフォルダ作成、`cd` は移動、`ls` は一覧表示です。`~` は自分のホーム、`.` は現在地です。すでに web-app-course があれば、消さずに講師に確認してください。

## 3　GitとGitHubをつなぐ（40〜65分）

Gitは手元の変更履歴を管理します。GitHubはリポジトリを共有する場所です。ログインせずに[講座のトップ](https://github.com/u5u5u5u/web-app-course) が開けることを確認します。

```bash
git --version
git config --global user.name
git config --global user.email
```

Gitがない場合だけUbuntuで `sudo apt update && sudo apt install git` を実行します。名前とメールが設定済みなら変更不要です。空欄の項目だけ、下の例を自分の値に置き換えます。全リポジトリに適用されるので、メールは [GitHubの設定](https://github.com/settings/emails) にある非公開用アドレスを推奨します。

```bash
git config --global user.name "自分の表示名"
git config --global user.email "自分の非公開用メールアドレス"
```

### アカウントを作る（スライド21 補足）

登録済みならユーザー名を確認します。初めての人は [GitHubの登録ページ](https://github.com/signup) を開き、受信できるメールアドレス、パスワード、公開用のユーザー名を入力します。画面に従って本人確認とメール認証を済ませ、サインインします。登録や認証を待つ間は、下の「教材を取得」へ進めます。

### HTTPS認証（スライド22〜26）

ここでは後日のPushの準備をします。既存のHTTPS認証が使える人は「教材を取得」へ。今回はSSH鍵を作らず、HTTPSで接続します。

1. Ubuntuで `gh --version` を実行。未導入なら [GitHub CLI公式のDebian手順](https://github.com/cli/cli/blob/trunk/docs/install_linux.md#debian) の最初のインストール用コードをまとめてUbuntuで実行し、再度バージョンを確認します。古い版で認証に失敗した場合も講師と公式版を確認します。
2. `gh auth status` でアカウントを確認。未認証なら `gh auth login` を実行し、GitHub.com → HTTPS → Yes → Login with a web browser を選びます。
3. 自分が開始した認証のコードだけを [GitHubの認証画面](https://github.com/login/device) に入力し、アカウントを確認して許可します。コードやパスワードを画面共有しないでください。
4. Ubuntuに戻り、`gh auth status` で自分のアカウントと https を確認してから `gh auth setup-git` を実行します。SSHの設定がある人は変更前に講師へ相談してください。

### 教材を取得（スライド27）

```bash
cd ~/projects
git clone https://github.com/u5u5u5u/web-app-course.git
cd web-app-course
ls
explorer.exe .
```

最後の行はWSL用です。Macでは `open .`、Ubuntu単体ではファイルマネージャーを使います。materials・members・references が見えたら成功です。エディタでこの同じフォルダを開きます。

**Clone後**に講師にユーザー名だけを個別に伝えます。Collaboratorの招待が届いたら、第3回のPushまでに承認します。再Cloneは不要です。コードとコミット履歴は公開されるので、第2回のCommit前に非公開用メールアドレスを確認しましょう。

## 4　自分のページを作る（65〜80分）

[演習を開く](exercises/README.md) ｜ [入力見本](samples/index.html)

講師が指定した番号を使います。例として01番なら `members/member01/task-manager/index.html` を作ります。スライド29のコードを入力し、保存してChromeで開きます。

## 5　ブラウザで確かめる（80〜95分）

[演習の後半](exercises/README.md) でソース、Elements、Consoleを試します。最後に [解答例](solutions/index.html) と見比べましょう。

## 6　振り返り（95〜100分）

- [ ] 自分の番号のフォルダを開けた
- [ ] HTTPSでCloneできた
- [ ] 見出しと説明を変更し、保存して再読込できた
- [ ] Elementsの変更が消える理由を説明できる
- [ ] Consoleで計算結果とエラーを確認できた

[アンケート](feedback.md) に回答します。次回も今日のファイルを使います。今日はCommit・Push不要です。

[困ったとき・参考リンク](../../references/README.md) ｜ [講座トップ](../../README.md)
