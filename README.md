# Wireless AI Smart Hat for Hearing-Impaired Users

# Wireless AI Smart Hat for Hearing-Impaired Users

[![Journal](https://img.shields.io/badge/Journal-Electronics%202026-blue)](https://doi.org/10.3390/electronics15235616)
[![Publication](https://img.shields.io/badge/Publication-Published-success)](https://doi.org/10.3390/electronics15235616)
[![Platform](https://img.shields.io/badge/Platform-Raspberry%20Pi%205-red)](https://www.raspberrypi.com/)
[![AI](https://img.shields.io/badge/AI-Edge%20Computing-orange)]()
[![License](https://img.shields.io/badge/License-CC%20BY%204.0-green)](https://creativecommons.org/licenses/by/4.0/)

## Official Journal Publication

This project has been officially published in *Electronics* (MDPI), Volume 15, Issue 23, Article 5616, on November 30, 2026.

**Implementation of Visual Speech Assistance for Hearing-Impaired Users Using a Raspberry Pi-Based Smart Hat**

- Journal: Electronics
- Publication Date: November 30, 2026
- Accepted Date: November 17, 2026
- Volume: 15
- Issue: 23
- Article Number: 5616
- DOI: https://doi.org/10.3390/electronics15235616
- Article: https://www.mdpi.com/2079-9292/15/23/5616
- License: CC BY 4.0

## Project Overview

Wireless AI Smart Hat is a wearable visual assistance system designed to help individuals with hearing loss access speech information and recognize important environmental sounds.

The system integrates automatic speech recognition (ASR), acoustic event detection (AED), and direction-of-arrival (DoA) estimation into a Raspberry Pi-based edge computing platform.

By converting auditory information into visual feedback through an OLED display and LED indicators, the system provides an alternative way to perceive spoken conversations and environmental warning sounds.

All AI processing is performed locally, enabling offline operation without continuous cloud connectivity.

## System Architecture

![System Architecture](docs/system_architecture.png)

The proposed system consists of three main processing modules:

1. Automatic Speech Recognition (ASR)
2. Hazardous Environmental Sound Detection
3. Direction-of-Arrival (DoA) Estimation

The processed results are integrated through a synchronization and display management mechanism before being presented to the user.

## Main Features

### 1. Offline Speech Recognition

The published system uses Sherpa as its offline speech recognition engine.

- Streaming speech recognition
- Local edge inference
- Real-time subtitle generation
- OLED text display
- Reduced dependence on network connectivity

### 2. Hazardous Environmental Sound Detection

YAMNet is used to classify environmental sounds.

Four target categories are evaluated:

- Alarm
- Car Horn
- Dog Bark
- Background

The system generates visual warnings when potentially hazardous sounds are detected.

### 3. Sound Source Localization

The system uses microphone-array signals and a TDoA-based localization method.

GCC-PHAT is applied to estimate the time difference of arrival between microphone signals.

The 360-degree horizontal plane is divided into eight directional regions:

- Front
- Front-Left
- Left
- Back-Left
- Back
- Back-Right
- Right
- Front-Right

### 4. Synchronization and Display Management

A multithreaded synchronization mechanism is implemented to coordinate concurrent AI inference.

The system incorporates:

- Dynamic inference scheduling
- CPU resource management
- Recognition-result synchronization
- Hazard-alert display priority
- Automatic subtitle and warning display management

Hazardous sound alerts receive higher display priority than ordinary speech subtitles.

## Hardware Configuration

The experimental platform described in the published article includes:

| Component | Specification |
|---|---|
| Main Computer | Raspberry Pi 5 |
| Memory | 16 GB RAM |
| Microphone | ReSpeaker 4-Mic Array |
| Display | SSD1322 OLED |
| Direction Indicators | 4 LEDs |
| Operating System | 64-bit Linux |
| Audio Processing | Multichannel Audio Input |
| Power | Portable Power Bank |

All hardware components are integrated into a wearable baseball-cap design.

## Experimental Results

### 1. Speech Recognition Comparison

Four offline speech recognition models were evaluated on Raspberry Pi 5.

| Model | CER (%) | TWAIT (s) |
|---|---:|---:|
| Sherpa | **1.18** | **0.375** |
| Vosk | 8.53 | 0.662 |
| Faster-Whisper (medium) | 2.06 | 18.659 |
| Whisper (medium) | 2.35 | 36.679 |

Sherpa achieved the lowest Character Error Rate (CER) and the shortest Time-Weighted Average Inference Time (TWAIT) among the evaluated models.

### 2. Noise Robustness Evaluation

Sherpa and Vosk were evaluated under different background noise conditions.

The experiments included:

- Babble Noise
- F16 Noise
- Factory Noise
- Street Noise
- White Noise

Three signal-to-noise ratio (SNR) conditions were tested:

- 10 dB
- 5 dB
- 0 dB

The results demonstrated that Sherpa maintained substantially lower character error rates than Vosk under noisy conditions.

### 3. Environmental Sound Recognition

YAMNet was evaluated using 440 real-world environmental audio recordings.

| Sound Category | Recognition Accuracy |
|---|---:|
| Alarm | 90.0% |
| Car Horn | 89.4% |
| Dog Bark | 93.1% |
| Background | 98.4% |

### 4. Confidence Threshold Analysis

Different confidence thresholds were evaluated to investigate the trade-off between detection precision and recall.

| Threshold | Accuracy | Macro F1 |
|---|---:|---:|
| **0.10** | **92.50%** | **92.46%** |
| 0.20 | 90.00% | 91.00% |
| 0.30 | 87.50% | 89.70% |

The threshold of 0.10 achieved the highest overall accuracy and macro F1 score.

### 5. Hardware Performance

The integrated system was evaluated under concurrent execution of speech recognition, environmental sound detection, and DoA estimation.

| Evaluation Metric | Result |
|---|---:|
| Average CPU Temperature | 47.32 °C |
| Maximum CPU Temperature | 50.50 °C |
| Average CPU Utilization | 24.01% |
| Average Memory Usage | 2936.08 MB |
| Speech Recognition Latency | 0.451 s |
| Hazardous Sound Alert Latency | 0.015 s |
| DoA Indication Latency | 0.491 s |
| Average Power Consumption | 2.77 W |

No thermal throttling was observed during the reported experiment.

### 6. User Experience Evaluation

A usability evaluation was conducted with 33 individuals with hearing loss.

The questionnaire covered four dimensions:

- Subtitle Readability
- Sound Localization
- Wearing Comfort
- Overall Usability

The adapted SUS-transformed score was:

**65.15 ± 10.82**

The results indicated relatively positive evaluations of subtitle readability and overall system operation, while wearing comfort remains an important area for improvement.

## Prototype

![Smart Hat Prototype](docs/prototype.jpg)

The prototype integrates the Raspberry Pi, microphone array, OLED display, and LED direction indicators into a wearable hat.

## OLED Demonstration

![OLED Display](docs/oled_demo.png)

The OLED provides visual subtitles and environmental warning messages.

## LED Direction Demonstration

![LED Direction](docs/led_direction_demo.jpg)

LED indicators provide directional visual feedback corresponding to the estimated sound-source location.

## Repository Structure

```text
Wireless-AI-Smart-Hat/
│
├── docs/
│   ├── README.md
│   ├── TROUBLESHOOTING.md
│   ├── system_architecture.png
│   ├── system_flowchart.jpg
│   ├── prototype.jpg
│   ├── oled_demo.png
│   └── led_direction_demo.jpg
│
├── experiments/
│   ├── ASR/
│   ├── DoA/
│   └── YAMNet/
│
├── results/
│   ├── ASR/
│   ├── DoA/
│   └── YAMNet/
│
├── src/
│   ├── ASR/
│   ├── DoA/
│   ├── Integrated_System/
│   ├── OLED/
│   └── YAMNet/
│
├── .gitignore
├── LICENSE
├── requirements.txt
└── README.md
```

Note: The currently tracked source code includes earlier development and evaluation implementations. The complete Sherpa-based journal implementation and its corresponding reproducibility materials will be documented separately as they are added.

## Research Contributions

The major contributions of this research include:

1. A fully offline wearable AI assistance system deployed on Raspberry Pi 5.
2. Integration of speech recognition, hazardous sound detection, and sound-source localization.
3. A confidence-based synchronization and display arbitration mechanism.
4. Evaluation of speech recognition performance under different noise conditions.
5. Experimental validation of environmental sound recognition and hardware performance.
6. Usability evaluation involving 33 individuals with hearing loss.

## Future Improvements

- Improving wearable comfort and weight distribution.
- Enhancing hazardous sound detection in complex outdoor environments.
- Improving sound-source localization accuracy.
- Optimizing real-time inference and resource scheduling.
- Expanding environmental sound categories.
- Improving long-term battery performance.

## Citation

If you use this project in academic research, please cite the following publication:

Lu, C.-T., Yang, H.-Y., Wang, Z.-W., Yang, Y.-R., Huang, C.-W., Lu, Y.-Y., Lin, Y.-T., Hsu, A.-C., Wu, T.-Y., Chen, Y.-J., & Tsai, Y.-Y. (2026). Implementation of Visual Speech Assistance for Hearing-Impaired Users Using a Raspberry Pi-Based Smart Hat. *Electronics, 15*(23), 5616.

https://doi.org/10.3390/electronics15235616

## Acknowledgment

This research was supported by the National Science and Technology Council (NSTC), Taiwan, under Grant NSTC 115-2637-E-035-008.

---

**Official Publication:** [Electronics 2026, 15(23), 5616](https://doi.org/10.3390/electronics15235616)