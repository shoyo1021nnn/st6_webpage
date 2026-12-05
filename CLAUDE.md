# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 概要

オープンキャンパス用「スト6デモ コマンド説明」ページ。ポーズ（体の動き）で操作する格闘ゲームデモについて、各技のポーズのやり方・見本写真・ゲーム内動画を表示する静的サイト。

ビルド・lint・テストはない。各ページは HTML 1ファイルで完結している（CSS・JS はすべてインライン、外部ライブラリなし）。確認はブラウザで HTML を直接開くか、`python -m http.server` で配信して行う。

## 本番ページは2つ、コードは重複している

- `fighter_tool_for_PCVer.html` — 会場の PC／サイネージ用
- `fighter_tool_for_smartphoneVer.html` — スマホ用（PC版ヘッダーの QR コード `SF6_image/QR_SF6_manual_smartphoneVer.png` から誘導）

2ファイルは同じ元（`archive/fighter_tool_Ver13.html`）から派生したコピー。共有しているのは技データ `moves.js` だけで、それ以外の HTML・CSS・JS（メニュー生成や動画再生の関数、「スト6について」「画面説明」の文章など）はそれぞれに重複して書かれている。**`moves.js` 以外の共通部分を変えるときは両方に同じ変更を入れること。**

両者の主な違い:
- PC版のみ: デジタルサイネージ用の自動再生モード（`IDLE_TIMEOUT` 無操作で開始、`AUTOPLAY_INTERVAL` ごとに次の技へ）と、↑↓キーでの技切り替え
- スマホ版のみ: ポーズ画像の `src` にも `encodeURI()` をかけている（iOS で日本語パスが壊れる対策）
- `@media` 内のレイアウト（スマホ版は横スクロールのカードメニューなど）

## ページの構造（両ファイル共通）

- `<head>` 冒頭のスクリプトで `prompt()` によるパスワード確認（`correctPassword`）。クライアント側だけのチェックなので、ソースを見れば誰でもパスワードを読める
- `moves.js` の `moveGuideData` 配列が全技の定義。両ページがメインのスクリプトの直前に `<script src="moves.js">` で読み込み、`initMenu()` がこの配列からメニューのカードを生成する。技の追加・変更は `moves.js` だけを編集すれば足りる
  - HTML を直接開いた場合（`file://`）にも動くよう、`moves.js` は通常のスクリプトとして読み込んでいる。`import`/`export`（ES モジュール）に変えると `file://` で動かなくなる
  - `poseImg` / `gameVideo` は文字列か配列。配列で渡すと、ポーズ画像は横に並べて表示し、動画は順番に連続再生する（右上に `1 / 2` のバッジが付く）
  - `category`（`基本` / `近距離攻撃` / `遠距離攻撃`）でタグの色が決まる → `getCategoryColorRGB()`
- 右側の表示は `moveViewer`（技）、`aboutViewer`（スト6について）、`screenViewer`（画面説明）の3つの div を `style.display` で切り替えている
- 動画は `gameVideo1` / `gameVideo2` の2つの `<video>` を交互に使い、`onloadeddata` 後にクロスフェードさせる（切り替え時に暗転しないようにするダブルバッファリング）

## アセット

- `SF6_pose/` — 見本ポーズ写真（ファイル名は英語）
- `SF6技動画/` — ゲーム内動画（フォルダ名・ファイル名が日本語）。パスを `src` に入れるときは `encodeURI()` を通すこと
- `SF6_image/` — ロゴ・アイコン・QR コード・画面説明画像
- `SF6技動画/` は `.gitignore` に書かれているが、既存の動画はそれより前にコミット済みなので、git では今も追跡されている

## その他

- `archive/` は開発途中の旧バージョン（Ver1〜13）。どこからも参照されておらず、編集対象ではない
- コミットメッセージは日本語
