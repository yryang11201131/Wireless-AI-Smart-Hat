# Journal Experimental Results

This directory summarizes the experimental results reported in:

Implementation of Visual Speech Assistance for Hearing-Impaired Users Using a Raspberry Pi-Based Smart Hat.

DOI: https://doi.org/10.3390/electronics15235616

## 1. Speech Recognition Comparison

| Model | CER (%) | TWAIT (s) |
|---|---:|---:|
| Sherpa | 1.18 | 0.375 |
| Vosk | 8.53 | 0.662 |
| Faster-Whisper (medium) | 2.06 | 18.659 |
| Whisper (medium) | 2.35 | 36.679 |

Sherpa achieved the lowest CER and TWAIT among the evaluated models.

## 2. Noise Robustness

The speech recognition models were evaluated under:

- Babble Noise
- F16 Noise
- Factory Noise
- Street Noise
- White Noise

SNR conditions:

- 10 dB
- 5 dB
- 0 dB

Sherpa demonstrated better recognition robustness than Vosk under different noise conditions.

## 3. Environmental Sound Recognition

YAMNet was evaluated using 440 environmental audio recordings.

| Category | Accuracy (%) |
|---|---:|
| Alarm | 90.0 |
| Car Horn | 89.4 |
| Dog Bark | 93.1 |
| Background | 98.4 |

## 4. Confidence Threshold Analysis

| Threshold | Accuracy (%) | Macro Precision (%) | Macro Recall (%) | Macro F1 (%) |
|---|---:|---:|---:|---:|
| 0.10 | 92.50 | 93.06 | 92.50 | 92.46 |
| 0.20 | 90.00 | 93.06 | 90.00 | 91.00 |
| 0.30 | 87.50 | 94.23 | 87.50 | 89.70 |

The threshold of 0.10 achieved the highest accuracy and macro F1 score.

## 5. Hardware Performance

| Metric | Result |
|---|---:|
| Average CPU Temperature | 47.32 °C |
| Maximum CPU Temperature | 50.50 °C |
| Average CPU Utilization | 24.01% |
| Average Memory Usage | 2936.08 MB |
| Speech Recognition Latency | 0.451 s |
| Hazardous Sound Alert Latency | 0.015 s |
| DoA Indication Latency | 0.491 s |
| Average Power Consumption | 2.77 W |

## 6. User Experience Evaluation

Participants: 33 individuals with hearing loss.

| Evaluation Dimension | Mean ± SD |
|---|---:|
| Subtitle Readability | 3.86 ± 0.76 |
| Sound Localization | 3.74 ± 0.76 |
| Wearing Comfort | 3.00 ± 1.15 |
| Overall Usability | 3.71 ± 0.80 |

Adapted SUS-transformed score:

65.15 ± 10.82

## Reference

Lu et al. (2026). Electronics, 15(23), 5616.

https://doi.org/10.3390/electronics15235616

Note: These values are transcribed from the published article and are not independent remeasurements.