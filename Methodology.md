

```markdown
# Section 1 – Initial Hardware & Firmware Setup

This section covers all physical and firmware preparation steps required to establish communication between the ESP32-CAM and the Raspberry Pi within the isolated LAN environment.

---

## 1. Assemble Hardware

1. Unbox all components:  
   - ESP32-CAM (OV2640)  
   - FTDI USB-to-Serial Adapter  
   - Raspberry Pi 4 (4 GB or 8 GB)  
   - 256 GB microSD card  
   - OpenWrt router  
   - Ethernet cables (×3)  
   - 5 V 3 A power supply for Pi  
   - 5 V 2 A power supply for ESP32-CAM  

2. Connect the Raspberry Pi to:  
   - Power supply  
   - HDMI monitor and keyboard (for initial setup)  
   - Router via Ethernet  
   - Insert microSD card (pre-flashed with Debian 12 or Ubuntu 24.04 Lite)

3. Connect the router’s WAN port to a temporary network for package updates.  
   (This connection will later be isolated.)

---

## 2. Flash ESP32-CAM Firmware

1. Wire the ESP32-CAM to the FTDI adapter:  
   | ESP32-CAM Pin | FTDI Pin |  
   |---------------|-----------|  
   | 5 V | 5 V |  
   | GND | GND |  
   | U0R | TX |  
   | U0T | RX |  
   | IO0 | GND (during flashing only) |  

2. Plug the FTDI into the Raspberry Pi or a laptop USB port.  

3. Open the Arduino IDE or esptool terminal on the host system.  

4. Flash the ESP32-CAM example firmware that streams over HTTP or RTSP.  

5. Once upload completes, remove IO0 ↔ GND jumper and press RESET on the board.  

6. Open a serial monitor (115200 baud).  
   - Verify boot messages.  
   - Confirm “Camera ready” and assigned IP address output.

---

## 3. Verify Camera Stream

1. Connect the ESP32-CAM to the OpenWrt router’s Wi-Fi SSID.  

2. On the router’s admin page, confirm the device appears in DHCP leases.  

3. From the Raspberry Pi terminal, ping the camera’s IP address.  
```

ping 192.168.x.x

```

4. Use FFplay or VLC on the Pi to verify the stream:  
```

ffplay [http://192.168.x.x:81/stream](http://192.168.x.x:81/stream)

```
or  
```

ffplay rtsp://192.168.x.x:554/mjpeg

```

5. Confirm live video output appears.  
If feed is unstable, reduce resolution or frame rate in firmware.

---

## 4. Prepare Raspberry Pi Environment

1. Update the system:  
```

sudo apt update && sudo apt upgrade -y

```

2. Install required base packages:  
```

sudo apt install python3 python3-pip ffmpeg git -y

```

3. Enable SSH and note the Pi’s IP address.  

4. Confirm the Pi can access the camera’s stream locally using FFmpeg:  
```

ffmpeg -i [http://192.168.x.x:81/stream](http://192.168.x.x:81/stream) -f null -

```

---

## 5. Establish Initial LAN Connectivity

1. Connect the router LAN port → switch → Raspberry Pi and admin PC.  

2. Disable WAN port access temporarily to begin isolated testing.  

3. Ping between Pi ↔ camera ↔ admin PC to verify local reachability.  

4. Record the IP addresses for all devices:  
- Camera (ESP32-CAM)  
- Raspberry Pi (Server)  
- Admin workstation  

5. Save this topology for use in Section 2 (Network Configuration).

---

## 6. Expected Results

- ESP32-CAM successfully flashed and reachable on the local network.  
- Raspberry Pi can receive and display live feed via FFmpeg or OpenCV.  
- All devices visible in router DHCP leases table.  
- No WAN traffic required for operation.

---

## 7. Deliverables

- Screenshot of serial monitor showing camera boot and IP.  
- Screenshot of Pi terminal displaying video stream from FFplay/FFmpeg.  
- Text record of IP assignments and topology.

```
