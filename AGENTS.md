# pxt-jtbricktiles Development Guide

pxt-jtbricktilesは、[jtBrickTiles](https://github.com/jtLabHIU/jtBrickTiles) の環境のうち、micro:bitの中で動くものを持つリポジトリです。

Issue、ブランチ、PR、ユーザーに確認する操作、引き継ぎなどの共通の決まりは、jtBrickTilesの `AGENTS.md` に従います。
IssueもjtBrickTilesに置きます。PRには `jtLabHIU/jtBrickTiles#<番号>` の形で書きます。変更の経緯は、PRの本文に書きます。

## 構成

- `jtbricktiles.ts`・`pxt.json`：MakeCodeの拡張機能として使うために必要なファイルです。`test.ts` は、拡張機能をコンパイルして確かめるためのファイルです。
- `microbit/`：Bluetoothで使うmicro:bitのプログラムとhex。jtBrickTilesの配布フォルダーに同梱します。`jtbricktiles-gatt-check` は開発用で、同梱しません。

MakeCodeは、一番上の `pxt.json` の `files`・`testFiles` に書いたファイルだけを受け取ります。`microbit/` は拡張機能を使う人には渡りません。
`pxt.json` と `jtbricktiles.ts` は、一番上から動かしません。

## 拡張機能を変えるとき

- `bluetooth` に依存させません。MakeCodeのユーザープログラムで「無線」と一緒に使えなくなるためです。Bluetoothの送り受けは `microbit/` のプログラムが行います。
- 固定のhexを作るMakeCodeの版（V2はv7、V1はv4）でもコンパイルできる書き方にします。
- V1の容量とメモリーに注意します。
  - 「無線」と一緒に使えることを必須とし、容量の空きを8000バイト以上に保ちます（`check.yml` で確かめます）。
  - 音の命令は、`useSounds` のブロックを置いたときだけ取り込まれる形を保ちます。
  - コンパイルできても、動作中にメモリーが足りず020で止まることがあります。V1の実機で確かめます。
- V2専用の部品の印（`parts`）が付いた関数を直接使いません。V1に書き込むとき、MakeCodeが「互換性のないコード」の画面を出すためです。
- 命令と返答の形式は、scratch-editorの `jtmicrobit/`・`scratch3_jtmicrobit`、s3hとそろえます。やりとりの形を変えたときだけ `PROTOCOL_VERSION` の番号を上げます。
  命令の一覧は `microbit/jtbricktiles-uart/README.md` にあり、変えたときは一緒に直します。

## マージの前に

MakeCodeはGitHubから直接取り込むため、`main` へのマージは、使う人への公開に近い意味を持ちます。動作が変わる変更は、実機での確認をマージの前に済ませます。

## 固定のhexを作り直すとき

- `microbit/build.sh` で作ります（jtBrickTilesの環境では `jtBrickTiles build microbit`）。確認用の `jtbricktiles-gatt-check` だけは、READMEの手順でMakeCodeの画面から作ります。
- 使ったMakeCodeの版が `THIRD_PARTY_NOTICES.md` の表と違うと、`build.sh` は置き換えずに止まります。GATT版は最新のMakeCodeで作るため、版が上がると止まります。
- UART版は、`v1/pxt.json`・`v2/pxt.json` に書いたコミットの拡張機能を取り込みます。先に拡張機能の変更だけのPRをマージし、
  次のPRで、両方を `main` のコミットの番号に書き換えてhexを作り直します。作業ブランチのコミットは、Squashすると `main` に残らないためです。
- hexに含まれるソフトウェアやその版が変わった場合は、`THIRD_PARTY_NOTICES.md` と `licenses/` も直します。
- V1とV2の実機で確かめてからマージします。

## テスト

- PRを出したときと `main` に入ったときに `check.yml` が、今のMakeCodeと次の版（beta）でコンパイルし、V1の容量の空きを確かめます。毎週月曜にも動きます（数時間遅れることがあります）。
- PR以外で失敗すると、このリポジトリにIssueができます。MakeCodeの大きな版が変わった場合は、Issueの項目を実機で確かめてから `VERIFIED_VERSION` を書き換えます。
