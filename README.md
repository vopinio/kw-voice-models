# kw-voice-models

Model files for the voice remover in the Kate Wand Home Recorder. The files themselves are release assets, not in the
repository.

## MelBandRoformer-Kim-4s-w16.onnx

Release [`kim-mel-roformer-4s-w16-v1`](../../releases/tag/kim-mel-roformer-4s-w16-v1).

- 460,221,411 bytes, SHA-256 `59f25e220b61adbde527b890431e8a9c12a15bd2c7b63cfb48071b2ced03d1ea`
- **Weights:** Kim's Mel-Band RoFormer, vocals ([KimberleyJSN/melbandroformer](https://huggingface.co/KimberleyJSN/melbandroformer)),
  MIT. Thank you, Kim.
- **What we did:** exported it to ONNX for 4-second pieces (176,400 samples at 44.1 kHz), with the few operations that
  Core ML can't run restated as ones it can, and matrix multiplications written so their weights load as data. Then the
  large weight matrices were stored in half precision, each cast back to float32 at load, so the model still computes
  in float32. It matches the original PyTorch model to about 60 dB on a piece.
- **Input** `spec` [1, 2050, 401, 2]: the STFT of both channels (n_fft 2048, hop 441, periodic Hann, centred with
  reflect padding), row = frequency bin × 2 + channel, last axis real and imaginary.
  **Output** `mask` [1, 1, 2050, 401, 2]: a complex mask of the same layout. The voice is the inverse STFT of
  spectrum × mask (with the DC bin zeroed).
- The model's metadata says the same (`model_type` mel_band_roformer, `n_fft`, `hop_length`, `stem` vocals).

## Licence

MIT: see [LICENSE](LICENSE).
