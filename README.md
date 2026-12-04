# jsr

[![JSR Scope](https://jsr.io/badges/@kuboon)](https://jsr.io/@kuboon)
[![release](https://github.com/kuboon/jsr/actions/workflows/release.yml/badge.svg)](https://github.com/kuboon/jsr/actions/workflows/release.yml)
[![pages](https://github.com/kuboon/jsr/actions/workflows/pages.yml/badge.svg)](https://github.com/kuboon/jsr/actions/workflows/pages.yml)

[JSR](https://jsr.io/@kuboon) に公開している Deno パッケージのモノレポ。
各パッケージは 1 ディレクトリ = 1 パッケージで、ルートの Deno ワークスペースに
まとめてある。

## Packages

| Package                                                                     | ディレクトリ                                      | 説明                                                                                     | バッジ                                                                                                                                                                                                                            |
| --------------------------------------------------------------------------- | ------------------------------------------------- | ---------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [@kuboon/kv](https://jsr.io/@kuboon/kv)                                     | [`kv/`](./kv)                                     | バックエンド非依存の Key-Value ストア抽象                                                | [![JSR](https://jsr.io/badges/@kuboon/kv)](https://jsr.io/@kuboon/kv) [![score](https://jsr.io/badges/@kuboon/kv/score)](https://jsr.io/@kuboon/kv/score)                                                                         |
| [@kuboon/md](https://jsr.io/@kuboon/md)                                     | [`md/`](./md)                                     | Mermaid/Shiki 対応の unified ベース Markdown → HTML 変換                                 | [![JSR](https://jsr.io/badges/@kuboon/md)](https://jsr.io/@kuboon/md) [![score](https://jsr.io/badges/@kuboon/md/score)](https://jsr.io/@kuboon/md/score)                                                                         |
| [@kuboon/file-server-behavior](https://jsr.io/@kuboon/file-server-behavior) | [`file-server-behavior/`](./file-server-behavior) | GitHub Pages / Vercel の静的ファイル配信ルールをエミュレート                             | [![JSR](https://jsr.io/badges/@kuboon/file-server-behavior)](https://jsr.io/@kuboon/file-server-behavior) [![score](https://jsr.io/badges/@kuboon/file-server-behavior/score)](https://jsr.io/@kuboon/file-server-behavior/score) |
| [@kuboon/onboarding-kit](https://jsr.io/@kuboon/onboarding-kit)             | [`onboarding-kit/`](./onboarding-kit)             | JSON シナリオで動く、フレームワーク非依存のプロダクトツアー用カスタムエレメント          | [![JSR](https://jsr.io/badges/@kuboon/onboarding-kit)](https://jsr.io/@kuboon/onboarding-kit) [![score](https://jsr.io/badges/@kuboon/onboarding-kit/score)](https://jsr.io/@kuboon/onboarding-kit/score)                         |
| [@kuboon/qrcode-gen](https://jsr.io/@kuboon/qrcode-gen)                     | [`qrcode-gen/`](./qrcode-gen)                     | ゼロ依存の QR コードエンコーダ(モジュール配列を返すのみ)                                 | [![JSR](https://jsr.io/badges/@kuboon/qrcode-gen)](https://jsr.io/@kuboon/qrcode-gen) [![score](https://jsr.io/badges/@kuboon/qrcode-gen/score)](https://jsr.io/@kuboon/qrcode-gen/score)                                         |
| [@kuboon/tailwindcss-deno](https://jsr.io/@kuboon/tailwindcss-deno)         | [`tailwindcss-deno/`](./tailwindcss-deno)         | Tailwind CSS v4 を Deno で動かす `@tailwindcss/node` 相当                                | [![JSR](https://jsr.io/badges/@kuboon/tailwindcss-deno)](https://jsr.io/@kuboon/tailwindcss-deno) [![score](https://jsr.io/badges/@kuboon/tailwindcss-deno/score)](https://jsr.io/@kuboon/tailwindcss-deno/score)                 |
| [@kuboon/share-element](https://jsr.io/@kuboon/share-element)               | [`share-element/`](./share-element)               | X/LINE/Threads 等のシェアボタンを備えたカスタムダイアログエレメント                      | [![JSR](https://jsr.io/badges/@kuboon/share-element)](https://jsr.io/@kuboon/share-element) [![score](https://jsr.io/badges/@kuboon/share-element/score)](https://jsr.io/@kuboon/share-element/score)                             |
| [@kuboon/bgm](https://jsr.io/@kuboon/bgm)                                   | [`bgm/`](./bgm)                                   | Web Audio でゲーム BGM を鳴らす土台(イントロ付きループ・クロスフェード・音量バス)        | [![JSR](https://jsr.io/badges/@kuboon/bgm)](https://jsr.io/@kuboon/bgm) [![score](https://jsr.io/badges/@kuboon/bgm/score)](https://jsr.io/@kuboon/bgm/score)                                                                     |
| [@kuboon/chat-element](https://jsr.io/@kuboon/chat-element)                 | [`chat-element/`](./chat-element)                 | 要素ピッカー付きのストリーミングチャットパネル(カスタムエレメント、フレームワーク非依存) | [![JSR](https://jsr.io/badges/@kuboon/chat-element)](https://jsr.io/@kuboon/chat-element) [![score](https://jsr.io/badges/@kuboon/chat-element/score)](https://jsr.io/@kuboon/chat-element/score)                                 |
| [@kuboon/native-map-url](https://jsr.io/@kuboon/native-map-url)             | [`native-map-url/`](./native-map-url)             | 端末に合わせて Apple マップ / Google マップを開くリンクを作る                            | [![JSR](https://jsr.io/badges/@kuboon/native-map-url)](https://jsr.io/@kuboon/native-map-url) [![score](https://jsr.io/badges/@kuboon/native-map-url/score)](https://jsr.io/@kuboon/native-map-url/score)                         |

## 開発

```sh
# 全パッケージのテスト
deno task test
```

## デモページ

[`demo/`](./demo) に、ブラウザで動くパッケージをまとめて試せる 1 枚の HTML
ページがある。`deno bundle` で `dist/` にビルドし、`.github/workflows/pages.yml`
が GitHub Pages に公開する（PR ごとにプレビューも出る）。

```sh
deno task build
deno run -R --allow-net jsr:@std/http/file-server dist
```

`demo/` には `deno.json` を置かないこと。リリースワークフローが JSR
パッケージとして publish しようとする。

## 新しいパッケージの追加

1. ルートに新しいディレクトリを作り、`deno.json`（`name` / `version` /
   `exports`）を置く。
2. ルート `deno.json` の `workspace` にそのディレクトリを追加する。
3. この README の Packages 表に 1 行足す（バッジ列も忘れずに）。

リリースは `.github/workflows/release.yml` が自動で行う。main への push 時に
パッケージディレクトリを自動検出し、`deno.json` の `name@version` タグが未作成の
ものだけ JSR へ publish してタグを打つ。ワークフロー自体を編集する必要はない。

## License

[MIT](./kv/LICENSE)
