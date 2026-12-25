# Webアプリ開発基礎講座

全6回で、今日やることを追加・完了・削除・保存できるタスク管理アプリを作ります。最初の一歩は、自分で書いた見出しをブラウザに表示することです。

**[第1回を始める](materials/lesson01/README.md)**　｜　[HTML演習](materials/lesson01/exercises/README.md)　｜　[困ったとき](references/README.md)

**[第2回を始める](materials/lesson02/README.md)**　｜　[第2回の配布ファイル](materials/lesson02/starter/)

## 教材を手元に置く

公開教材のCloneにアカウント・ログイン・招待は不要です。Ubuntuで初回のみ実行します。初めての人は第1回の手順を先に開いてください。

```bash
mkdir -p ~/projects
cd ~/projects
git clone https://github.com/u5u5u5u/web-app-course.git
cd web-app-course
ls
```

## 自分の作業場所

講師から指定された番号を開き、task-manager に index.html を作ります。

[01番](members/member01/task-manager/)　｜　[02番](members/member02/task-manager/)　｜　[03番](members/member03/task-manager/)　｜　[04番](members/member04/task-manager/)　｜　[05番](members/member05/task-manager/)

[06番](members/member06/task-manager/)　｜　[07番](members/member07/task-manager/)　｜　[08番](members/member08/task-manager/)　｜　[09番](members/member09/task-manager/)　｜　[10番](members/member10/task-manager/)

- 自分の番号だけを編集します。exercises は個別練習用です。教材と他の人のファイルは変更しません。
- パスワード、認証コード、APIキー、個人情報は書き込みません。
- 第1回は保存まで。第2回は `main` でPullし、最後に個人ブランチ（01番なら `member01`）を作ってから、自分の変更をCommitします。第3回で認証し、個人ブランチをPushします。強制Pushは使いません。

## 講座の流れ

| 回 | テーマ | できるようになること |
| --- | --- | --- |
| 1 | Web入門・環境構築 | HTMLを表示し、開発者ツールで調べる |
| 2 | [HTML・CSS](materials/lesson02/README.md) | 入力欄と一覧を配置する |
| 3 | JavaScript基礎 | タスクをデータとして扱う |
| 4 | DOM・イベント | 追加・完了・削除を実装する |
| 5 | データ保存 | 再読み込み後にタスクを復元する |
| 6 | 総合演習 | 改善案を実装し、テストして共有する |

## 講師用メモ

開始前に番号を割り当てます。Clone後に参加者のGitHubユーザー名を個別に確認し、Collaboratorに招待します。第3回のPush前に承認を確認します。配布用ZIPと回答用紙を準備します。導入5分、Webの仕組み10分、環境25分、Git25分、HTML15分、DevTools10分、予備5分、[振り返り](materials/lesson01/feedback.md)5分です。認証中の人も先にCloneできます。通信障害時はZIPに切り替えます。
