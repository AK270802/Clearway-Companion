# Clearway Companion

A wearable prototype that helps visually impaired people notice what is around them.

**Paper:** SSRN (Elsevier), 2024. DOI [10.2139/ssrn.4809356](https://doi.org/10.2139/ssrn.4809356)

```mermaid
flowchart LR
  Cam[Camera] --> Det[Object detection] --> Speech[Spoken feedback]
  Sensors[Ultrasonic and PIR sensors] --> Haptic[Vibration motor]
```

**Hardware:** Raspberry Pi 4, camera, ultrasonic sensor, PIR sensor, vibration motor  
**Software:** Python, picamera2, gTTS, hosted detection model; YOLOv8 training notebook

## Setup

The detection script runs on a Raspberry Pi with the hardware above and needs `picamera2`, `roboflow`, `ultralytics`, `opencv-python`, `gTTS` and `pygame`.

```bash
export ROBOFLOW_API_KEY=your-key
python sub_process_v2.py
```

## Evaluation

The paper reports qualitative testing only. It describes YOLOv4 running on the device, while the code here calls a hosted model and the notebook trains YOLOv8. The figures below are not from the paper.

Early YOLOv8 baseline from the notebook, 25 epochs, validated on 29 images (91 objects):

| Precision | Recall | mAP50 | mAP50-95 |
|---|---|---|---|
| 0.43 | 0.26 | 0.24 | 0.17 |

This is not good enough to rely on for safety. It needs far more labelled data, latency measurement on the device and testing with users.

## Roadmap

- Evaluate one detection model on a held-out set and time it on the Raspberry Pi.
- Environment mapping (SLAM) and directional guidance.
- Better distance estimation.

## License

Copyright (c) 2024 Akshay Vijay Panchal. Released under the [GNU AGPL-3.0](LICENSE).
