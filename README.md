# ESP32-S3 AI EYE Vision

An ESP32-S3 development board for prototyping connected devices with a camera, voice interaction, and two round displays. The repository includes the reference firmware and the hardware design files.

![ESP32-S3 AI EYE Vision development board](docs/ai-eye-vision-board.png)

## Reference hardware

| Feature | Details |
| --- | --- |
| MCU and connectivity | ESP32-S3 with Wi-Fi |
| Camera | OV2640 reference design with a parallel camera interface |
| Displays | Two 1.28-inch round GC9A01 displays, 240 × 240 pixels each |
| Audio | Microphone and speaker interfaces |
| Hardware files | [Altium PCB project and schematics](ai-eye-vision-hardware.zip) |
| Firmware pin mapping | [Board GPIO definitions](main/boards/doit-ai-eye-vision/config.h) |

## Build and flash

Install ESP-IDF 5.4 or later and run these commands in an ESP-IDF terminal.

```sh
git clone https://github.com/ESP32S-com/ESP32-S3-AI-EYE-Vision.git
cd ESP32-S3-AI-EYE-Vision
idf.py set-target esp32s3
idf.py menuconfig
```

Under **Xiaozhi Assistant → Board Type**, select **Doit-AI-EYE-VISION**, then save and exit. Connect the board with a USB data cable and replace `PORT` with its serial port, such as `COM5` on Windows.

```sh
idf.py build
idf.py -p PORT flash monitor
```

You can develop and flash your own ESP-IDF firmware. Use the schematics and GPIO definitions to bring up the camera, displays, and audio interfaces. The Xiaozhi reference application uses a compatible backend for its online assistant features.

## Camera evaluation

For full-page document capture, test A4 framing, focus, and the legibility of print and handwriting at the intended mounting distance and under typical desk lighting. The OV2640 design is the reference camera configuration. Validate any alternative camera and lens with the intended enclosure and working distance.

## Credits and license

Thanks to [SmartArduino](https://github.com/SmartArduino/DOIT_ESPS3_AI_EYE_Vision) for the original board repository, and to the [Xiaozhi ESP32](https://github.com/78/xiaozhi-esp32) and [Xiaozhi ESP32 server](https://github.com/xinnan-tech/xiaozhi-esp32-server) projects.

[Original demo video](https://www.bilibili.com/video/BV15578zTEWF/) · [MIT license and copyright notice](LICENSE)
