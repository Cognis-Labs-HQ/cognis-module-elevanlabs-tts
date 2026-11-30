# 技術情報

ElevenLabs Speechは管理者設定と中断可能なサーバー側音声合成を提供します。音声はElevenLabsで生成され、内容の利用権限は呼び出し側が管理します。

## インターフェース

有効なモジュールはctxへ `elevenlabs-tts:synthesis` を公開します。`synthesize({text, language?, voiceId?, phonemes?}, signal?)` は `{mediaType, data}` を返します。`configured` は保存済みキーと既定の声がある場合に真となり、`revision` は設定保存時に変わります。任意の合成機能がなくても録音の利用を妨げてはいけません。

`/api/v1/modules/elevenlabs-tts/config` 以下のHTTP操作は管理者専用です。

- `GET` は秘匿された設定の読み取り、`PUT` は結合した設定の保存、`DELETE` は消去です。
- `POST /voices` は送信されたキーまたは保存済みキーで、ページ分割を含めて声を検索します。
- `POST /test` は現在のフォーム値から音声を生成し、no-storeヘッダー付きで返します。

無効な入力は `400`、JSONの上限超過は `413`、提供元や設定の失敗は安全なエラーで `502` を返します。無効時のエントリーは設定だけを公開し、合成機能は公開しません。

### インストール済みコマンドの構文

```text
cognisctl modules:elevenlabs-tts:voices
```

## 設定

`apiKey` は秘匿するパスワード、`voiceId` は必須の既定音声です。変更されていない秘密値と結合した後、両方が必要です。音声IDは英字、数字、アンダースコア、ハイフンの1～128文字です。任意の `testText` はプレビュー専用で保存されず、読み取りでは空文字を返します。

`module_elevenlabs_tts_config` に `db:executor` を通じて運用キー、声、リビジョンを保存します。無効化や再起動では保持され、`deleteContent` 指定のアンインストールで消去します。設定リクエストは16 KiBまでです。検索やプレビューではフォームを保存しません。

## 動作

空でない5,000 Unicode文字以下の入力が必要です。`voiceId` を省略すると保存済みの既定の声を使います。対応言語を指定すると `eleven_flash_v2_5`、言語を省略すると `eleven_multilingual_v2` を選びます。英語の `phonemes` は1,000 IPA文字までで、エスケープしたSSMLと `eleven_turbo_v2` を使用します。非対応言語は提供元への送信前に拒否します。

通信先はElevenLabsの固定HTTPSオリジンで、リダイレクトは拒否し、期限は60秒です。MP3応答は64 MiBまでです。提供元のライフサイクルに結び付いたAbortControllerが終了時に処理を中断します。各操作は専用の検証・実行フローを通り、無効時の設定では合成を登録しません。

管理者ガイドはキー入力、声の選択、検索、テスト生成、任意の再生を扱います。現在のフォーム値を使い、自動保存はしません。

## セキュリティ

読み取り時の秘匿は保存時暗号化ではありません。運用APIキーは設定データベース内に残るため、アクセスとバックアップを保護してください。内容の認可は合成前に呼び出し側が行い、この機能はStudyの公開範囲を判断しません。キー、文章、音声をログへ出力せず、ユーザー入力やプレビュー文をモジュールで保持しません。

## リファレンス

- [manifest.json](https://github.com/Cognis-Labs-HQ/cognis-module-elevanlabs-tts/blob/HEAD/manifest.json)
- [bootstrap.js](https://github.com/Cognis-Labs-HQ/cognis-module-elevanlabs-tts/blob/HEAD/bootstrap.js)
- [Cognis](https://github.com/Cognis-Labs-HQ/Cognis/blob/HEAD/src/docs/modules/external/TECHNICAL.en.md)

- [api/service.js](https://github.com/Cognis-Labs-HQ/cognis-module-elevanlabs-tts/blob/HEAD/api/service.js)
- [api/config.js](https://github.com/Cognis-Labs-HQ/cognis-module-elevanlabs-tts/blob/HEAD/api/config.js)
- [api/transport.js](https://github.com/Cognis-Labs-HQ/cognis-module-elevanlabs-tts/blob/HEAD/api/transport.js)
- [api/routes/config/index.js](https://github.com/Cognis-Labs-HQ/cognis-module-elevanlabs-tts/blob/HEAD/api/routes/config/index.js)

- [ホストのモジュール・文書標準](https://github.com/Cognis-Labs-HQ/Cognis/blob/HEAD/src/docs/standard/TECHNICAL.ja.md)
