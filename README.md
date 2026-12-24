# Kura（友達用アプリ配布サイト）

APKは、このリポジトリ（kura）のReleasesに置きます。各アプリのソースは非公開のままです。

## 公開のしかた（GitHub Pages）

1. GitHubで公開リポジトリ `kura` を作る
2. `index.html` と `apps.json` を置く
3. Settings → Pages → Branch を `main` / `/ (root)` にして保存
4. `https://mharuto0525.github.io/kura/` を友達に送る

## APKを載せる・更新する

アプリごとに、Releasesに1つずつ「リリース」を作ります。タグ名は `apps.json` の `tag` と同じにします。

| アプリ | タグ名 |
| --- | --- |
| Nexio | `nexio` |
| Pasha | `pasha-app` |
| Fukusou | `fukusou` |
| Gomi-sute | `gomi-sute` |
| Kadalog | `kadalog` |

1. Releases → Draft a new release
2. Choose a tag に、上の表のタグ名を入れて新規作成
3. Release title に、バージョン（例：`v1.0`）を入れる。サイトにこの文字が出ます
4. 説明欄に、更新内容を書く（サイトに出ます）
5. APKを添付して Publish release

更新するときは、そのリリースの Edit を開き、APKを差し替えて、タイトルと説明を書き換えます。タグは変えません。

## パスワードを変える

パスワードはハッシュ（暗号化した値）で入れてあります。変えるときは次の手順です。

```
printf '%s' '新しいパスワード' | sha256sum
```

出てきた英数字を、`index.html` の `PASSWORD_SHA256` に貼り替えます。

## 載せるアプリ・載せないアプリを決める

`apps.json` の各アプリの `"visible"` を切り替えます。`true` で載せる、`false` で載せません。

## 注意

- パスワードはページを隠すだけの簡易ロックです。URLを知っている人がコードを読めば回避できます。
- このリポジトリのReleasesにあるAPKは、リンクを知っていれば誰でも直接ダウンロードできます。
