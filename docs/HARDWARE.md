# Hardware Configuration

## 1. Computing Platform

The system uses Raspberry Pi 5 as its main edge computing platform.

| Component | Specification |
|---|---|
| Main Board | Raspberry Pi 5 |
| Memory | 16 GB RAM |
| Operating System | 64-bit Linux |
| Processing Architecture | Edge Computing |

## 2. Audio Input

ReSpeaker 4-Mic Array is used to capture environmental audio signals.

The microphone array provides multichannel audio input for:

- Automatic Speech Recognition
- Environmental Sound Detection
- Direction-of-Arrival Estimation

## 3. Display Module

The SSD1322 OLED display provides visual information.

Main functions:

- Speech subtitles
- Environmental sound warnings
- Direction information
- System status

## 4. LED Indicators

Four LED indicators provide additional visual feedback.

They are used to indicate the estimated direction of sound sources.

## 5. Power Supply

A portable power bank supplies power to the Raspberry Pi and peripheral modules.

The power consumption is evaluated during concurrent system operation.

## 6. Performance Reference

| Metric | Published Result |
|---|---:|
| Average CPU Temperature | 47.32 °C |
| Average CPU Utilization | 24.01% |
| Average Power Consumption | 2.77 W |
| Total System Weight | 390 g |

## 7. Reference

Lu et al. (2026).

https://doi.org/10.3390/electronics15235616