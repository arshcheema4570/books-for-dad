# Third-party notices — nano-edge-tts English voice

The English voice in this app is the offline **nano-edge-tts** (af_heart)
text-to-speech model. Its runtime is vendored under `vendor/nano-tts/`;
the ONNX models download once on first English playback (from Hugging
Face, `drmhse/nano-edge-tts-standalone`) and are then cached in the
browser. Inference runs with ONNX Runtime Web, loaded from the jsDelivr
CDN.

| Component | License | Source |
|---|---|---|
| nano-edge-tts model + front end (`drmhse/nano-edge-tts-standalone`) | Apache-2.0 | `drmhse/nano-edge-tts-standalone` on Hugging Face |
| af_heart voice style (Kokoro-82M voice pack) | Apache-2.0 | Kokoro-82M (`hexgrad/Kokoro-82M`) |
| ONNX Runtime Web 1.22.0 | MIT | Microsoft — loaded from jsDelivr |

Hindi audio uses the device's built-in voice; no third-party voice files
ship for Hindi.
