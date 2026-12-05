# Synchronization and Display Arbitration

## 1. Overview

The proposed smart hat integrates multiple AI processing modules on a Raspberry Pi 5 edge computing platform.

The system executes the following modules concurrently:

- Sherpa: Offline Automatic Speech Recognition
- YAMNet: Hazardous Environmental Sound Detection
- DoA: Direction-of-Arrival Estimation

Because these modules have different inference times and computational requirements, synchronization is necessary to prevent CPU contention, audio buffer overflow, and display conflicts.

## 2. Multithreaded Processing

The system adopts a multithreaded architecture to coordinate audio acquisition and AI inference.

The main processing modules operate concurrently:

1. Audio acquisition
2. Speech recognition
3. Environmental sound classification
4. Sound source direction estimation
5. Display management

## 3. Dynamic Load Balancing

To reduce CPU contention during concurrent inference, the system dynamically adjusts the YAMNet inference interval according to the Sherpa processing state.

Each audio block contains 1024 samples, corresponding to approximately 64 ms.

| Operating Condition | Audio Blocks | Approximate Interval |
|---|---:|---:|
| Normal Operation | 8 | 0.51 s |
| Sherpa High-Load State | 16 | 1.02 s |

During normal operation, YAMNet performs inference after accumulating eight audio blocks.

When Sherpa enters a high-load speech recognition state, the YAMNet inference interval is increased to sixteen audio blocks.

This strategy allocates additional computational resources to speech recognition while maintaining environmental sound monitoring.

## 4. Display Priority Management

The OLED display uses a priority-based output mechanism.

The priority order is:

1. Hazardous sound alerts
2. Speech recognition subtitles
3. System status information

When a hazardous sound is detected, its warning message immediately overrides the current OLED content.

After the hazardous event ends and the predefined timeout period elapses, the system returns to displaying speech subtitles or clears the screen.

## 5. Speech Recognition Confidence

The published study also describes a confidence-based synchronous evaluation mechanism for Chinese and English speech recognition outputs.

When either recognition model detects the end of an utterance, the system retrieves and compares the outputs of both models.

Recognition results with confidence scores below 0.4 are discarded as invalid noise.

This mechanism helps reduce invalid recognition outputs and display conflicts.

Note: The 0.4 speech recognition confidence threshold is different from the YAMNet environmental sound detection thresholds evaluated in the paper.

## 6. Expected Benefits

The synchronization strategy is designed to:

- Reduce CPU resource contention.
- Reduce audio streaming buffer overflow risks.
- Coordinate concurrent AI inference.
- Prevent OLED display overwriting.
- Prioritize safety-related warning information.
- Improve overall system stability.

## 7. Reference

Lu et al. (2026).

Implementation of Visual Speech Assistance for Hearing-Impaired Users Using a Raspberry Pi-Based Smart Hat.

Electronics, 15(23), 5616.

https://doi.org/10.3390/electronics15235616