# Technical Reference

ElevenLabs Speech exposes administrator configuration and a cancellable server-side synthesis capability. Generated audio comes from ElevenLabs; consumers retain content authorization.

## Interfaces

The enabled module publishes `elevenlabs-tts:synthesis` through ctx. `synthesize({text, language?, voiceId?, phonemes?}, signal?)` resolves `{mediaType, data}`; `configured` requires a saved key and default voice, and `revision` changes on configuration save. Missing optional speech must not prevent a consumer from using recordings.

All HTTP configuration actions are administrator-only under `/api/v1/modules/elevenlabs-tts/config`:

- `GET` reads concealed settings; `PUT` saves merged settings; `DELETE` clears them.
- `POST /voices` discovers voices using the submitted or saved key, including pagination.
- `POST /test` accepts the current form values and returns audio with no-store headers.

Invalid input returns `400`, oversized JSON returns `413`, and provider/configuration failures return `502` with a safe error. The declared disabled entrypoint exposes configuration actions but never the synthesis capability.

### Installed command syntax

```text
cognisctl modules:elevenlabs-tts:voices
```

## Configuration

`apiKey` is a concealed password and `voiceId` is the required default voice. Saving requires both after merging unchanged concealed values. Voice IDs accept 1–128 letters, digits, underscores or hyphens. Optional `testText` is used only for a preview: it is excluded from persistence and reads return an empty phrase.

`module_elevenlabs_tts_config` stores the operational key, voice and revision through `db:executor`. Disable and restart preserve settings; uninstall with `deleteContent` clears them. Configuration bodies are limited to 16 KiB. Discovery and preview do not save form values.

## Behavior

Input requires nonempty text of at most 5,000 Unicode characters. Without `voiceId`, synthesis uses the saved default. Explicit supported language codes select `eleven_flash_v2_5`; omitting language selects `eleven_multilingual_v2`. English `phonemes` accepts at most 1,000 IPA characters and selects `eleven_turbo_v2` with escaped SSML. Unsupported languages fail before provider dispatch.

Requests use a fixed HTTPS ElevenLabs origin, reject redirects and have a 60-second deadline. MP3 responses are bounded to 64 MiB. A provider-lifetime AbortController cancels pending operations during teardown. Each service action executes an owned validate/execute flow; disabled configuration omits synthesis registration.

The administrator guide covers key entry, voice selection, discovery, test generation and optional playback. It uses current form values and does not save settings automatically.

## Security

Concealment on reads is not encryption at rest: the operational API key remains in the configuration database. Protect database access and backups accordingly. Consumers authorize content before synthesis; the capability does not decide Study visibility policy. Logs omit keys, text and audio. User text and preview phrases are not retained by the module.

## Reference

- [manifest.json](https://github.com/Cognis-Labs-HQ/cognis-module-elevanlabs-tts/blob/HEAD/manifest.json)
- [bootstrap.js](https://github.com/Cognis-Labs-HQ/cognis-module-elevanlabs-tts/blob/HEAD/bootstrap.js)
- [Cognis](https://github.com/Cognis-Labs-HQ/Cognis/blob/HEAD/src/docs/modules/external/TECHNICAL.en.md)

- [api/service.js](https://github.com/Cognis-Labs-HQ/cognis-module-elevanlabs-tts/blob/HEAD/api/service.js)
- [api/config.js](https://github.com/Cognis-Labs-HQ/cognis-module-elevanlabs-tts/blob/HEAD/api/config.js)
- [api/transport.js](https://github.com/Cognis-Labs-HQ/cognis-module-elevanlabs-tts/blob/HEAD/api/transport.js)
- [api/routes/config/index.js](https://github.com/Cognis-Labs-HQ/cognis-module-elevanlabs-tts/blob/HEAD/api/routes/config/index.js)

- [Host module and documentation standards](https://github.com/Cognis-Labs-HQ/Cognis/blob/HEAD/src/docs/standard/TECHNICAL.en.md)
