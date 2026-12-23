# readthis-voices

Voice archives for the ReadThis app (assets only, no code).

The files in the `voices-v1` release are byte-identical copies of Piper voice packs published by the
[sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx/releases/tag/tts-models) project. They are copied unmodified, so the
upstream file names and checksums apply. `SHA256SUMS` lists the expected checksum of each file.

Download URL pattern: `https://github.com/stenstrand/readthis-voices/releases/download/voices-v1/<file>`

Only voices whose licence allows redistribution are mirrored. The licence and attribution of each voice is in
[LICENSES.md](LICENSES.md). Each archive also carries its own model card or README with the licence text from its author.

Publishing is on demand only (no build runs on push): after changing `SHA256SUMS`, run `gh workflow run publish-voices.yml --repo stenstrand/readthis-voices`, or Actions, "publish-voices", "Run workflow".

## Dictation model

Release `dictation-v1` holds `sherpa-onnx-nemo-parakeet-tdt-0.6b-v3-int8.tar.bz2`, a byte-identical copy of the file in the sherpa-onnx
[asr-models](https://github.com/k2-fsa/sherpa-onnx/releases/tag/asr-models) release. Its checksum is in `DICTATION_SHA256SUMS`
and its licence in [LICENSES.md](LICENSES.md). Publish with `gh workflow run publish-dictation.yml --repo stenstrand/readthis-voices`,
or Actions, "publish-dictation", "Run workflow". To roll back, delete the release asset: the app then falls back to the upstream URL.
