# Voice licences and attribution

Each voice below is a separate work with its own licence. The archives are redistributed unmodified.

| Voice | Archive | Licence | Source |
|---|---|---|---|
| thorsten (German) | vits-piper-de_DE-thorsten-high | CC0 1.0 (public domain dedication) | Thorsten-Voice dataset by Thorsten Müller, https://github.com/thorstenMueller/Thorsten-Voice |
| faber (Portuguese, Brazil) | vits-piper-pt_BR-faber-medium | CC0 1.0 | https://github.com/OHF-Voice/voice-datasets |
| claude (Spanish, Mexico) | vits-piper-es_MX-claude-high | Apache License 2.0 | https://huggingface.co/spaces/HirCoir/Piper-TTS-Spanish |
| siwis (French) | vits-piper-fr_FR-siwis-medium | CC BY 4.0 | SIWIS French Speech Synthesis Database, University of Edinburgh, https://datashare.is.ed.ac.uk/handle/10283/2353 |
| miro (German) | vits-piper-de_DE-miro-high | CC BY-NC-SA 4.0 | OpenVoiceOS, https://huggingface.co/OpenVoiceOS/pipertts_de-DE_miro |
| pratham (Hindi) | vits-piper-hi_IN-pratham-medium | CC BY-NC-SA 4.0 | Trained by PravalX, https://github.com/PravalX; dataset https://github.com/AI4Bharat/indicnlp_corpus |

CC BY-NC-SA 4.0 means: credit the author, no commercial use, and share adaptations under the same licence. The miro and
pratham packs are mirrored here for use in a free app only.

Not mirrored here (licence unclear, fetched from the upstream release only): paola (Italian) and huayan (Mandarin).

Licence texts: CC0 https://creativecommons.org/publicdomain/zero/1.0/ , CC BY 4.0
https://creativecommons.org/licenses/by/4.0/ , CC BY-NC-SA 4.0 https://creativecommons.org/licenses/by-nc-sa/4.0/ ,
Apache-2.0 https://www.apache.org/licenses/LICENSE-2.0

## Dictation model (release `dictation-v1`)

`sherpa-onnx-nemo-parakeet-tdt-0.6b-v3-int8.tar.bz2`: "parakeet-tdt-0.6b-v3" by NVIDIA, licensed CC BY 4.0
(https://creativecommons.org/licenses/by/4.0/), https://huggingface.co/nvidia/parakeet-tdt-0.6b-v3. Exported to ONNX and quantised
to int8 by the sherpa-onnx project; mirrored here without further change.

## Kokoro (release `kokoro-v1`)

`kokoro-multi-lang-v1_0.tar.bz2`: Kokoro v1.0 by hexgrad, licensed Apache 2.0 (https://www.apache.org/licenses/LICENSE-2.0),
https://huggingface.co/hexgrad/Kokoro-82M. Exported to ONNX by the sherpa-onnx project; mirrored here without further change.
The archive carries its `LICENSE` file and the espeak-ng data it needs.
