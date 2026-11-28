# Changes from Underdog Woof

This is a converted version of Underdog Woof (a Derivative under the Underdog Non-Commercial License 1.0).

- Converted the numpy weights in woof_int8.npz to three ONNX graphs (prefix, step, decoder) with export_woof_onnx.py.
- Re-quantized MatMul weights to int8 per channel for ONNX Runtime; decoder convolutions are float32.
- Voice prefixes saved as raw float32 files.
- No retraining; outputs were checked against the original numpy runtime (see parity numbers printed by the export).
