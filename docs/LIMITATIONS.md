# System Limitations and Future Improvements

## 1. Speech Recognition Limitations

Although Sherpa provides offline speech recognition, recognition performance may still be affected by:

- Background noise
- Multiple speakers
- Accents and pronunciation differences
- Overlapping speech
- Microphone placement

Future improvements:

- Improve noise suppression.
- Optimize streaming recognition.
- Expand multilingual speech support.

## 2. Environmental Sound Detection Limitations

YAMNet classifies environmental sounds based on learned audio features.

Potential limitations include:

- Similar acoustic characteristics between sound categories.
- Low-volume environmental sounds.
- Overlapping sound events.
- Unseen environmental conditions.

Future improvements:

- Expand the environmental sound dataset.
- Improve classification under noisy conditions.
- Evaluate additional hazardous sound categories.

## 3. Sound Localization Limitations

The DoA module estimates sound direction using microphone-array signals.

Localization performance may be affected by:

- Background noise
- Sound reflections
- Reverberation
- Microphone positioning
- Multiple simultaneous sound sources

Future improvements:

- Improve TDoA estimation.
- Evaluate localization in more complex environments.
- Improve directional stability.

## 4. Wearability Limitations

The prototype integrates several electronic components into a wearable hat.

Potential improvement areas include:

- Overall weight
- Wearing comfort
- Component arrangement
- Battery endurance
- Long-term usability

## 5. Future Research Directions

Future development will focus on:

1. Improving speech recognition accuracy.
2. Enhancing environmental sound detection.
3. Increasing DoA localization robustness.
4. Reducing hardware power consumption.
5. Improving wearable comfort.
6. Conducting more extensive real-world usability evaluations.

## 6. Reference

Lu et al. (2026).

https://doi.org/10.3390/electronics15235616