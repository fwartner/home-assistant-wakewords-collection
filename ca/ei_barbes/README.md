# Ei Barbes

By [vmasmitja](https://github.com/vmasmitja)

This model reacts to `Ei Barbes`.

Trained locally with the openWakeWord automatic training pipeline and synthetic Piper voices in Catalan (`ca_ES`) and Spanish (`es_ES`, `es_MX`).

## Files

- `ei_barbes.tflite` — Home Assistant openWakeWord add-on
- `ei_barbes.onnx` — openWakeWord Python / ONNX runtime

## Home Assistant

1. Copy `ei_barbes.tflite` to `/share/openwakeword/`.
2. Restart the openWakeWord add-on.
3. Reload the Wyoming openWakeWord integration.
4. Select **Ei Barbes** in the voice assistant pipeline.

Recommended threshold: `0.5`.

## Training

```
target_phrase = ei barbes
n_samples = 3000
n_samples_val = 500
augmentation_rounds = 2
model_type = dnn
layer_size = 32
steps = 50000
max_negative_weight = 1500
target_false_positives_per_hour = 0.2
```

Hard-negative phrases used during training include `ei barres`, `les barbes`, `hola barbes` and `ei carles`.

The `.tflite` was converted from the same trained weights as the `.onnx` (input `[1,16,96]`).

Training data has mixed licenses, so this model is intended for non-commercial personal use.
