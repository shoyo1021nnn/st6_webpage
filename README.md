# st6_webpage

オープンキャンパス用「スト6デモ コマンド説明」ページ。ポーズで操作する格闘ゲームデモについて、各技のポーズのやり方・見本写真・ゲーム内動画を紹介します。

## 公開URL

https://shoyo1021nnn.github.io/st6_webpage/

| ページ | 用途 |
|---|---|
| [トップ](https://shoyo1021nnn.github.io/st6_webpage/) | PC版・スマホ版の選択 |
| [PC版](https://shoyo1021nnn.github.io/st6_webpage/fighter_tool_for_PCVer.html) | 会場のPC・モニター用。10秒間操作がないと技を自動で順番に表示（↑↓キーでも切り替え可） |
| [スマホ版](https://shoyo1021nnn.github.io/st6_webpage/fighter_tool_for_smartphoneVer.html) | 来場者のスマートフォン用。PC版ヘッダーのQRコードから開けます |

PC版・スマホ版は閲覧時にパスワードを求めます。

`main` ブランチに push すると GitHub Pages に自動で反映されます。

## 技の追加・変更

`moves.js` の `moveGuideData` 配列を編集します。PC版・スマホ版の両方がこのファイルを読み込むので、1か所直せば両方に反映されます。

画像は `SF6_pose/`、動画は `SF6技動画/` に置きます。

## フォルダ構成

| パス | 内容 |
|---|---|
| `SF6_image/` | ロゴ・アイコン・QRコードなど |
| `SF6_pose/` | 見本ポーズ写真 |
| `SF6技動画/` | ゲーム内の技動画 |
| `archive/` | 開発途中の旧バージョン（公開ページからは使われていません） |
