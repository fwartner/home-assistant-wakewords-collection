# Hey Coast House

## hey_coast_house.tflite / hey_coast_house.onnx

This model reacts to `Hey Coast House`. Both files are the same model: use the
`.tflite` with the Home Assistant openWakeWord add-on, or the `.onnx` with
anything that runs ONNX wake word models.

Tested and working daily on an Echo Dot (2nd gen) running EchoMuse, including
with music playing in the background. Recommended threshold: 0.5.

### Training

Trained with openWakeWord's automatic training pipeline (via the EchoMuse
`oww_forge` trainer), entirely from synthetic speech (Piper LibriTTS-R voices),
on CPU.

```
target_phrase = ["hey coast house"]
n_samples = 30000
n_samples_val = 2000
steps = 50000
model_type = dnn, layer_size = 32
max_negative_weight = 1500
target_false_positives_per_hour = 0.2
```

### Results

```
Final Model Accuracy: 0.785
Final Model Recall: 0.571
Final Model False Positives per Hour: 0.27
```

The recall figure is measured on hard, noisy synthetic test clips; real voices
score much higher (around 0.97 on a USB microphone).

### Notes

The `.tflite` was rebuilt in TensorFlow from the `.onnx` weights; both give the same
scores.

Trained on datasets with mixed licenses; for non-commercial personal use only.
