# Hey Lara

I thought that en_GB southern english female voice sounded like Lara Croft, so thought I'd create a custom wake word to address her.

Both models were retrained in December 2026 on synthetic speech from many Piper voices and
accents (English, Czech, Russian and others; male and female) with public noise, music and
room impulse responses. No private recordings were used.

## hey_lara.onnx (recommended)

Reacts to `Hey Lara` and `Miss Croft`. A bare `Lara` is trained as a negative, so the name
said in conversation does not wake it. Suggested threshold: **0.7**.

## lara.onnx

Reacts to `Lara`, `Hey Lara` or `Miss Croft`, like the previous model. Suggested threshold:
**0.7** (0.5 hears more, at about one false wake every five hours of speech and TV).

## Results

False wakes: openWakeWord's own validation set (`validation_set_features.npy`, 10.7 hours of
speech, music and noise with no wake word). Recall: 2000 synthetic test clips per model,
spoken by voices held out of training; real voices score higher, so compare the rows rather
than reading the numbers as absolute.

| model | threshold | recall | false wakes / hour |
|---|---|---|---|
| previous lara.onnx, on `lara` clips | 0.5 | 27% | 0.00 |
| new lara.onnx | 0.7 | 30% | 0.00 |
| new lara.onnx | 0.5 | 39% | 0.19 |
| previous lara.onnx, on `hey lara` clips | 0.7 | 31% | 0.00 |
| new hey_lara.onnx | 0.7 | 53% | 0.09 |
| new hey_lara.onnx | 0.5 | 60% | 0.56 |

0.09 per hour is a single false wake in the 10.7 hours.

### Training

```
lara.onnx:     max_negative_weight = 5000, target_false_positives_per_hour = 0.1
hey_lara.onnx: max_negative_weight = 1500
positives:     "lara", "hey lara", "miss croft" (lara.onnx) / "hey lara", "miss croft" (hey_lara.onnx),
               as text and as IPA in several accents
negatives:     near misses ("hey laura", "hey clara", "hey alexa", "miss crawford", "lara croft" for hey_lara, ...)
               plus everyday sentences in each voice's language
```
