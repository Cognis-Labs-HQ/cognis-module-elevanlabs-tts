# Usage

Generate spoken audio with a configured ElevenLabs account for authorized Cognis features.

## Prerequisites

An administrator needs an ElevenLabs API key, an available voice and network access to the provider. Previewing settings does not save them.

## Examples

1. In Administration → Modules, open ElevenLabs Settings. Configuration remains available while the module is disabled.
2. Enter the ElevenLabs API key. Choose Discover Voices and select a default voice, or enter a known voice ID if discovery is unavailable.
3. Enter a short test phrase and generate audio. Play the returned preview to check pronunciation and the chosen voice. Discovery and preview use the form's current values without saving them.
4. Save the key and default voice, then enable the module. The test phrase is not retained as configuration.
5. In a supported Cognis feature, request pronunciation. A saved default voice makes synthesis ready; that feature still determines which content may use generated speech.

To list voices using saved administrator settings:

```sh
cognisctl modules:elevenlabs-tts:voices
```

A successful command returns provider voice choices. It does not change the saved default voice. To rotate a key, replace it in Settings and save; leaving an existing concealed key unchanged retains it.

## Expected Results

A valid preview returns playable audio. General synthesis becomes ready only after a key and default voice are saved; an absent or disabled provider does not replace uploaded recordings.

## Troubleshooting

If voice discovery fails, verify provider access and credentials or enter a known voice ID manually. Unsupported languages, excessive text and provider errors reject generation rather than returning invented audio.
