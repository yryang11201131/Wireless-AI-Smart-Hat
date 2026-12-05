# Direction-of-Arrival (DoA) Estimation

## 1. Overview

The smart hat incorporates a sound-source localization module to estimate the direction of incoming sounds.

The system uses microphone-array audio signals and a Time Difference of Arrival (TDoA)-based estimation method.

## 2. GCC-PHAT Algorithm

Generalized Cross-Correlation with Phase Transform (GCC-PHAT) is used to estimate the time difference between microphone signals.

The cross-correlation is calculated in the frequency domain.

The estimated time delay is obtained from the peak of the GCC-PHAT correlation function.

## 3. Time Difference of Arrival

The time difference of arrival between two microphones is used to estimate the direction of the incoming sound.

The relationship can be expressed as:

Δt = τ2 - τ1

where:

- Δt is the estimated time difference.
- τ1 and τ2 represent the sound arrival times at two microphones.

The time difference is related to the microphone spacing and the speed of sound.

## 4. Direction Classification

The estimated direction is mapped into eight horizontal directional regions.

| Direction | Abbreviation |
|---|---|
| Front | F |
| Front-Left | FL |
| Left | L |
| Back-Left | BL |
| Back | B |
| Back-Right | BR |
| Right | R |
| Front-Right | FR |

## 5. Visual Feedback

The estimated direction is converted into visual information.

Four LED indicators provide directional feedback to the user.

The OLED display can also present relevant direction information.

## 6. Performance Evaluation

The direction estimation system was evaluated in eight directional regions.

Each region was tested 30 times.

The previously recorded results were:

| Direction | Correct Results |
|---|---:|
| Front | 30/30 |
| Front-Left | 27/30 |
| Left | 29/30 |
| Back-Left | 28/30 |
| Back | 30/30 |
| Back-Right | 27/30 |
| Right | 29/30 |
| Front-Right | 30/30 |

These results represent the earlier directional evaluation and should not be interpreted as a new independent measurement.

## 7. Reference

Lu et al. (2026).

Implementation of Visual Speech Assistance for Hearing-Impaired Users Using a Raspberry Pi-Based Smart Hat.

Electronics, 15(23), 5616.

https://doi.org/10.3390/electronics15235616