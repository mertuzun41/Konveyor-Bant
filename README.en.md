[Türkçe](README.md) | **English**

# Vision-Based Conveyor Belt System

A prototype that classifies objects with a computer vision model running on Jetson Orin Nano and physically sorts them using ESP32-S3-controlled servo mechanisms.

**Status:** The prototype was completed and functionally tested. A demo video is published in this repository.

## Operating Principle

1. A camera captures an image of the object on the conveyor.
2. Jetson Orin Nano classifies the object as glass, plastic, metal, or other.
3. The class information is sent to the ESP32-S3 over UART.
4. The ESP32-S3 triggers the relevant servo, directing the object into the appropriate compartment.
5. For the other class, no servo is triggered and the object continues along the conveyor.

## System Components

| Unit | Role |
|---|---|
| Jetson Orin Nano and camera | Computer vision and classification |
| ESP32-S3 | UART message processing and actuator control |
| Three servo mechanisms | Routing glass, plastic, and metal |
| 12 V, 30 RPM geared DC motor | Conveyor motion |
| 3D-printed frame | Mechanical support and arrangement |

The computer vision model is YOLO-based. Its version, training data, and weights are not published in this repository.

## Communication and Control

UART messages: `CAM`, `PLASTIK`, `METAL`, `DIGER`.

The ESP32-S3 uses GPIO1 and GPIO3 for UART, and GPIO10, GPIO11, and GPIO12 for the servos. TX and RX are cross-connected. Servo motion was set to approximately 45°, and delays were adjusted to the travel time from the detection point to the sorting mechanism.

## Test Scope

The prototype was checked for UART message reception, triggering only the relevant servo, servo return to the initial position, and timing alignment between classification and mechanical motion.

Numerical classification accuracy, dataset size, processing rate, and sorting time per object are not published in this repository.

## My Contribution

I worked on electronic control, embedded software, and system integration. I connected the Jetson Orin Nano, ESP32-S3, servos, and conveyor motor. I developed the UART reception, class-dependent servo control, and timing software, and analyzed data reception and triggering issues.

The conveyor frame and mechanical sorting mechanisms were developed as a team effort.

## Demo Video

- [Watch on Google Drive](https://drive.google.com/file/d/1qUov9pwTNbksjieNlt11IqZle5tGBnqP/view?usp=sharing)
- [Video file in the repository](WhatsApp%20Video%202026-06-11%20at%2021.11.43.mp4)

## Published Contents

The repository includes the demo video. ESP32 control code, the Jetson application, model weights, and mechanical source files are not included in the current repository.

[Mert Uzun - Project Portfolio](https://github.com/mertuzun41/Projeler/blob/main/README.en.md) | [LinkedIn](https://www.linkedin.com/in/mert-uzun-b74459308)
