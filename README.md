# 社会科 Web教材

中学校社会科の授業で使うWeb教材を置くリポジトリです。GitHub Pagesで公開しています。

- トップ（教材一覧）：`index.html`
- 教材は1つにつき1フォルダ（例：`tokyo-ikkyoku/`）。フォルダの中に `index.html` を置く
- 新しい教材を足したら、トップの `index.html` の一覧にも1行足す

## 教材
| フォルダ | 内容 |
|---|---|
| `kanto-honsha/` | 東京に集まる本社と情報 3Dツアー（中2地理・関東地方③・プリント㉔） |
| `tokyo-ikkyoku/` | 東京一極集中 3Dツアー（中2地理・関東地方） |

## 授業モード（クラスコード）
先生がひらいた駅まで生徒が進める形。学校のApps Script（斉藤の学校アカウント「東京一極集中ツアー 判断の集計」）のページから開く。
- 生徒用：`https://script.google.com/a/macros/fujisawa-kng.ed.jp/s/AKfycbwN0AMh7N5CTJEx9wU43X4uXi-p4WeED8KAxDDviLoDiU7XOZd-w3P2fNH2oILpoVk/exec?a=tour&tour=<フォルダ名>`
- 先生用：その最後に `&t=1`（学校アカウントだけでログインしたブラウザで開く）
- 使えるフォルダ：`kanto-honsha`・`tokyo-ikkyoku`（新しく足すときは Apps Script の `TOURS` にも足す）
- GitHub Pages のリンクは、いつでも全部動く版（家での復習用）

※ 生徒の名前や番号など、個人情報は置かない（公開リポジトリのため）。
