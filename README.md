ESP32-CAM Wi-Fi Live Video Streaming

Rajan Robotics – Vision to Reality

Project Overview

This project demonstrates a wireless camera monitoring system using the ESP32-CAM AI Thinker development board.

The ESP32-CAM captures images through its OV2640 camera module and streams live video over Wi-Fi. Users can connect a smartphone or computer to the ESP32-CAM access point and view the camera feed directly in a web browser.

No internet connection or separate mobile application is required.

Features

- Live camera video streaming
- Wi-Fi access point operation
- Smartphone and computer browser access
- No internet connection required
- Adjustable image resolution
- Browser-based camera interface
- Compact embedded camera system

Hardware Requirements

Component| Quantity
ESP32-CAM AI Thinker| 1
OV2640 camera| 1
FTDI USB-to-TTL programmer| 1
Regulated 5V supply| 1
Jumper wires| As required

Board Information

Board: ESP32-CAM AI Thinker
Camera: OV2640
Programming interface: UART
Camera interface: Parallel camera interface

FTDI Connections

FTDI| ESP32-CAM
TX| U0R (GPIO 3)
RX| U0T (GPIO 1)
GND| GND
External 5V supply| 5V

For uploading:

- Connect GPIO 0 to GND.
- Reset the board to enter programming mode.
- Upload the sketch.
- Disconnect GPIO 0 from GND.
- Reset the board to start execution.

Use a stable regulated 5V supply. Do not rely on an underpowered FTDI 3.3V output.

Arduino IDE Requirements

- Arduino IDE
- ESP32 board package
- ESP32-CAM AI Thinker board selection

The sketch uses the ESP32 camera driver supplied with the ESP32 Arduino board package. No separate camera library is required.

Wi-Fi Configuration

The ESP32-CAM creates its own Wi-Fi access point.

Parameter| Value
SSID| Rajan_Robotics
Password| RR123456
Camera page| http://192.168.4.1
Video stream| http://192.168.4.1:81/stream

How to Use

1. Connect the camera module to the ESP32-CAM.
2. Connect the FTDI programmer for uploading.
3. Upload the Arduino sketch using the AI Thinker ESP32-CAM board selection.
4. Disconnect GPIO 0 from GND.
5. Reset the ESP32-CAM.
6. Connect your smartphone or computer to the Rajan_Robotics Wi-Fi network.
7. Enter the password RR123456.
8. Open http://192.168.4.1 in a browser.
9. View the live camera stream.

Working Principle

1. The OV2640 camera captures image frames.
2. The ESP32-CAM processes the camera data.
3. The camera driver generates JPEG frames.
4. ESP32-CAM creates a Wi-Fi access point.
5. An HTTP server provides the camera webpage.
6. A separate streaming endpoint sends a continuous sequence of JPEG frames.
7. The browser displays the live video.

Applications

- Educational camera monitoring prototypes
- Embedded vision demonstrations
- Wireless camera projects
- IoT learning systems
- Remote visual monitoring in controlled environments

Learning Outcomes

- ESP32-CAM hardware interfacing
- Camera module operation
- JPEG image capture
- Wi-Fi access point configuration
- HTTP web server programming
- Multipart video streaming
- Embedded image processing fundamentals

Troubleshooting

Camera initialization failed

- Check that the camera ribbon cable is correctly seated.
- Confirm the board selection is AI Thinker ESP32-CAM.
- Check the power supply.

Brownout or repeated restart

- Use a stable regulated 5V supply with adequate current capacity.
- Check power and ground connections.

Upload failed

- Confirm GPIO 0 is connected to GND during flashing.
- Check TX/RX cross-connections.
- Press RESET when the IDE begins connecting.

Video is slow

- Reduce the camera resolution.
- Improve the Wi-Fi signal.
- Avoid connecting too many clients.

Security and Privacy

- This demonstration uses an open local Wi-Fi access point protected by the configured password.
- Change the default password before using the system.
- Use only in locations where you have permission to record.
- Inform people when camera monitoring is in use.
- Do not expose the camera stream directly to the public internet.

This is an educational prototype, not a certified security camera system.

Project Information

Project Number: 19
Project Name: ESP32-CAM Wi-Fi Live Video Streaming
Organisation: Rajan Robotics
Tagline: Vision to Reality
Registration: UDYAM-TN-27-0023934

License

This project is provided for educational and demonstration purposes. You may adapt it for learning and non-commercial projects with appropriate attribution.

---
![ESP32-CAM Wi-Fi Live Video Streaming - Rajan Robotics](ESP32_CAM_WiFi_Live_Video_Streaming.png)
---

Rajan Robotics – Vision to Reality
