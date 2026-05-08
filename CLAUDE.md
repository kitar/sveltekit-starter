# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## プロジェクト概要

SvelteKitで実装し、Cloudflare Workers（`@sveltejs/adapter-cloudflare`）にデプロイする想定のアプリケーション。

## よく使うコマンド

| 用途                                                      | コマンド                          |
| --------------------------------------------------------- | --------------------------------- |
| 開発サーバ起動（Vite, Node ランタイム）                   | `npm run dev`                     |
| 本番ビルド                                                | `npm run build`                   |
| ローカルで Worker として動作確認（ビルド + wrangler dev） | `npm run preview`                 |
| Cloudflare へデプロイ                                     | `npm run deploy`                  |
| 型チェック（`svelte-kit sync` も実行）                    | `npm run check`                   |
| Prettier チェック / 整形                                  | `npm run lint` / `npm run format` |
| Cloudflare バインディングの型再生成                       | `npm run cf-typegen`              |

テストランナーは未導入。

## 実装ガイドライン

- フレームワークはSvelte 5（およびSvelteKit）を採用。
- フォームを作る場合は:
  - `sveltekit-superforms` + `zod` v4 で実装する。
  - WebhookでGoogleチャットに送信する。
  - Webhook URLはシークレットとして扱う: `GOOGLE_CHAT_WEBHOOK_URL`
- シークレットを扱う場合は:
  - ローカル: `.env`に書く。現在のWranglerは`.env`も読めるので、`npm run dev`でも`npm run preview`でも`.env`ひとつあれば良い。
  - 本番: CloudflareのWebコンソールで直接登録する。

## 注意すべきこと

- 利用しているパッケージのバージョンに合致する情報に基づいて考える。
  - 知識が古い可能性がある場合は必ずsvelte関連のスキルやcontext7を活用して正しい情報を参照すること。
- ユーザーの判断を過信しない。ユーザーは判断を誤ることがあるので、より優れた設計や実装アプローチが考えられる場合は積極的に提案する。
- コード内のコメント、コミットメッセージ、ユーザーへの回答は日本語で作成する。
