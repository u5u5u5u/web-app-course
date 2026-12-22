# 第2回 ｜ HTML・CSSでタスク管理画面を作ろう

**[配布教材を開く](starter/)**

第1回で作成した自分の `index.html` を使います。再CloneやPullは不要です。

- **個別に取得**　[style.css](starter/style.css) と [body.txt](starter/body.txt) を開き、各ファイルの右上にある「Download raw file」で保存します。
- **まとめて取得**　[リポジトリのトップ](../../) の「Code」→「Download ZIP」で全体を取得します。前回の作業フォルダの外に解凍し、`materials/lesson02/starter` を開きます。作業は必ず前回のフォルダで続けます。

## 準備（スライド4〜5）

1. [準備.txt](starter/準備.txt) を開きます。前回のファイルのバックアップ先は `web-app-course` の外にします。
2. 前回、自分で名前を変更したフォルダを開きます。自分の `index.html` と同じ場所に [style.css](starter/style.css) だけをコピーします。同名のファイルがある場合は上書きせず、講師に相談してください。
3. `index.html` の `<body>` と `</body>` は残し、その間だけを [body.txt](starter/body.txt) の内容に置き換えます。`title` の文字を「タスク管理」に変更します。
4. 保存してブラウザで開き、タイトル、カテゴリの選択欄、タスク一覧の見出しを確認します。CSSはスライド22で読み込みます。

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

## 変更を記録する（スライド29〜36）

自分の `index.html` があるフォルダで、講師と一緒に実行します。

```bash
pwd
ls
git status --short
git add -- index.html style.css
git diff --cached --name-status
git diff --cached
```

自分の2ファイルだけが記録対象になっていることを確認します。旧フォルダの削除や見覚えのない変更があれば、そのまま講師に相談してください。差分のページ送り画面は `q` で閉じます。

```bash
git commit -m "タスク管理画面を作成"
git log -1 --oneline
git status --short
```

今日は自分のPCに履歴を残すところまでです。GitHubへのPushとPullは第3回で行います。
