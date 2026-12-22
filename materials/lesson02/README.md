# 第2回 ｜ HTML・CSSでタスク管理画面を作ろう

第1回でCloneしたフォルダをそのまま使います。今回はフォルダ名を変更しません。作業場所は自分の `members/現在の名前/task-manager/` です。

## 1　前回の作業を確認する（スライド3〜4）

自分の作業フォルダをリポジトリの外にバックアップしてから、Ubuntuで次のコマンドを1行ずつ実行します。保存場所が異なる場合は、前回Cloneした場所に読み替えてください。

```bash
cd ~/projects/web-app-course
git status -sb
```

- 先頭が `## main...origin/main` であることを確認します。`behind` は手元が遅れているという意味です。
- 前回名前を変えた人は、旧フォルダのREADMEが ` D`、新フォルダが `??` と表示されることがあります。自分の旧名と現在の名前をメモします。
- 別のブランチ、`ahead`、教材や他の人の変更、心当たりのない変更があれば、先に講師に相談します。

## 2　GitHubから教材を取り込む（スライド4）

Cloneは最初にリポジトリを取得する操作、Pullは手元のリポジトリに更新を取り込む操作です。

```bash
git pull --no-rebase --ff-only origin main
ls materials/lesson02/starter
```

`Fast-forward` または `Already up to date.` と表示され、[配布フォルダ](starter/) に `body.txt`、`style.css`、`準備.txt` があれば成功です。エラーが出たら以降のGit操作を止め、表示を講師に見せてください。ファイルの削除や強制的な上書きは不要です。

## 3　自分のフォルダにコピーする（スライド5）

1. 配布元の [style.css](starter/style.css) をコピーし、自分の `index.html` と同じ場所に貼り付けます。同名ファイルがあれば上書き前に講師に相談します。
2. [body.txt](starter/body.txt) の中身をコピーし、自分の `index.html` の `<body>` と `</body>` の間だけを置き換えます。`title` の文字を「タスク管理」にします。
3. 保存してブラウザで開き、タイトル・カテゴリ・一覧見出しを確認します。CSSはスライド22で接続します。

配布元の `materials` は編集しません。Pullできない人は講師と確認のうえ、上のリンクから個別に教材を取得してHTMLの演習に進めます。

## 演習の進め方

| スライド | 記入場所 | 作業 |
| --- | --- | --- |
| 6〜8 | `index.html` の A・B | タスク名の入力欄と追加ボタンを作る |
| 9〜12 | `index.html` の C | 1件分の行を作り、複製して3件にする |
| 13〜16 | `index.html` の `head` 内 | `style` タグで配色と余白を試す |
| 17〜20 | ブラウザのDevTools | 余白と色を変え、再読み込みで元に戻ることを確かめる |
| 21〜22 | `style.css` の D | `style` の中身を移し、HTMLから `link` で読み込む |
| 23〜26 | `style.css` の E | Flexboxで入力欄と一覧を整える |
| 27〜28 | `style.css` の F | 学校のタグだけを青くする |

画面幅が700px以下のときは入力欄が縦に並びます。横並びを確認するときはブラウザの幅を広げてください。追加・削除のボタンは第4回で動かします。

## 4　自分の変更を選ぶ（スライド29〜33）

Ubuntuでリポジトリの一番上に戻ります。名前とメールが未設定の場合は補足スライド40を確認してください。

```bash
cd ~/projects/web-app-course
git config user.name
git config user.email
git status --short
git diff --cached --name-status
```

最後のコマンドに出力があれば、すでにステージされた変更があります。講師と確認してから進めます。

### 前回フォルダ名を変更した人

例は `member01` を `yugo` に変更した場合です。**旧名と現在の名前を両方とも自分のものに置き換えてください。** 下のコマンドは名前を再変更しません。旧パスの削除と新パス内のファイルを一緒に選びます。

```bash
git add -A -- "members/member01" "members/yugo"
```

### 名前を変更していない人

こちらだけを実行します。`member01` を自分のフォルダ名に置き換えてください。

```bash
git add -- "members/member01/task-manager/index.html" "members/member01/task-manager/style.css"
```

## 5　内容を確認してCommitする（スライド34〜36）

```bash
git diff --cached --name-status
git diff --cached
```

- 新しい `index.html` と `style.css` は `A` と表示されます。
- 前回名前を変えた人は、`exercises/README.md` と `task-manager/README.md` の移動も確認します。`R100` は内容が同じファイルの移動です。`D` と `A` に分かれていたら、旧名と新名の対応を確認します。
- 他の人のファイル、配布元、個人情報、不要なファイル、移動先のない削除が含まれていたらCommitせずに講師に相談します。差分のページ送り画面は `q` で閉じます。

確認できたら、前回名前を変更した人は次のコマンドを実行します。変更していない人はメッセージを「タスク管理画面を作成」にしてください。

```bash
git commit -m "作業フォルダ名の変更とタスク管理画面の作成"
git log -1 --oneline
git status --short
```

最新のメッセージを確認し、最後のコマンドが空なら完了です。変更が残っていたら追加で一括登録せず、講師に見せてください。今日はローカルのCommitまでです。認証とPushは第3回で行います。
