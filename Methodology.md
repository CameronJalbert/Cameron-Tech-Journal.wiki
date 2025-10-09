# Part 1 – Experimental Environment

## Pre-Environment Preparation
Before building the full environment, the first thing I need to do is make sure my **ESP32-CAM** works properly with **YOLO** for person detection.  
This step will confirm that my camera can stream a live feed to my local server and that YOLO can recognize familiar faces before setting up the rest of the lab.

### Goals
- Get the ESP32-CAM to stream video to my local system.  
- Use Ultralytics YOLO to detect and later train known faces.  
- Store detection results (frames and labels) locally for future use in the web dashboard.

### Resources
- [Ultralytics YOLO Quickstart Guide](https://docs.ultralytics.com/quickstart/)  
- [ESP32-CAM Documentation (Espressif)](https://www.espressif.com/en/products/socs/esp32)

---

## Overview
The experimental environment will replicate a **local-only doorbell camera system** made up of three core layers:  
1. The **camera endpoint**,  
2. The **local server**, and  
3. The **network isolation router**.

Everything I’m using is open-source or low-cost so it’s affordable, transparent, and easy to reproduce.

---

## 1 · Hardware Stack

### Camera Endpoint
I’ll be using a **$10 ESP32-CAM (OV2640)** for video capture using MJPEG/RTSP.  
If it doesn’t meet stability or quality needs, I’ll switch to an **ONVIF IP camera** that supports the same protocols.

### Local Server / NVR Node
My **Raspberry Pi 4 (4 GB)** or **Intel NUC** will act as the local host for the middleware stack.  
This system will handle live viewing, recording, and alerts.

### Storage Medium
I’ll use a **256 GB (or larger) microSD or SSD** to store clips based on motion detection.  
Later testing will measure bitrate, file sizes, and how long recordings can be stored.

### Router / Isolation Layer (OpenWrt)
Since I’m working on an organization’s network, I need my own local router to isolate everything.  
I’ll be using an **OpenWrt-compatible router**, such as:

- [TP-Link Archer A7 v5](https://www.amazon.com/TP-Link-AC1750-SmartWiFi-Router/dp/B079JD7F7G/)
- [GL-iNet AXT1800 (OpenWrt)](https://www.gl-inet.com/products/gl-axt1800/)

This router will broadcast a private SSID for my IoT camera and block all IoT → WAN traffic.

### Networking Fabric
A **5-port Gigabit switch** will connect my router, local server, and admin device for wired tests.

---

## 2 · Software and System Architecture

### Operating Systems and Network Layer
- **OpenWrt** will handle NAT, DHCP, and firewall segmentation between IoT, Server, LAN, and WAN.  
- **Debian 12** or **Ubuntu 24.04 LTS** will run on the local server.  
- **Tailscale (WireGuard)** will provide secure, encrypted remote access without opening public ports.

### Custom Middleware Suite
- **Stream Handler:** Python (FFmpeg + OpenCV) wrapper that restreams the camera feed as HLS.  
- **Storage Manager:** Records only when motion is detected, prunes old clips, and stores metadata in SQLite.  
- **Alert & RBAC Module:** Flask routes for login, user roles, and viewing alert logs.  
- **Configuration File:** Stores settings like retention time, storage paths, and privileges.  
- **System Services:** Automates startup, logging, and backups.

### Supporting Libraries and Tools
- **FFmpeg 6.x** – video processing and compression.  
- **OpenCV 4.8** – frame capture and motion detection.  
- **Flask 2.3 / FastAPI** – web framework for dashboard.  
- **SQLite 3** – lightweight database for events and users.  
- **Ultralytics YOLO v8** – known-person facial recognition testing.  
- **Firebase Cloud Messaging / AWS SNS** – possible alert system for sending event notifications.  
- **Tailscale CLI** – VPN management for remote access.

---

## 3 · Network Topology

| **Zone** | **Devices / Services** | **Permitted Traffic** | **Security Goal** |
|-----------|-----------------------|-----------------------|-------------------|
| **IoT Zone** | ESP32-CAM / Wi-Fi cameras | → Server: RTSP / HTTP only | Block vendor connections |
| **Server Zone** | Local webserver + storage | ↔ LAN / VPN only | Keep data local |
| **LAN Zone** | Laptops / phones | → Web UI / VPN | Allow user viewing securely |
| **WAN Zone** | Internet uplink | Updates only | Prevent direct exposure |

OpenWrt’s firewall rules and private SSID will enforce this structure.  
I’ll confirm proper isolation with packet captures on both the router’s WAN interface and the server’s NIC.

---

## 4 · Security and Access Model
- **VPN Tunneling:** Tailscale ensures private remote access without exposing ports.  
- **Web Authentication:** The web dashboard always requires login, even over VPN.  
- **RBAC:** Owner = full admin, Adult = alert acknowledgment and clip download, Guest = live view only.  
- **Data Integrity:** SHA-256 hashing for stored clips and event tracking in SQLite.

---

## 5 · Testing and Verification Tools
- **Wireshark / tcpdump** – analyze network traffic.  
- **datagen** – generate synthetic traffic for stress testing.  
- **ffprobe** – measure frame rate and bitrate.  
- **pytest** – confirm middleware modules work as expected.

---

## 6 · Potential Enhancements

| **Enhancement** | **Purpose** | **Added Value** | **License / Notes** |
|------------------|-------------|-----------------|---------------------|
| **Docker CE** | Containerize middleware + DB | Easier to redeploy | Apache 2.0 |
| **Grafana + Prometheus** | Real-time performance metrics | Monitor system health | Apache 2.0 |
| **Frigate NVR Integration** | Add object/person detection | Local AI expansion | MIT |
| **Node-RED / MQTT Bridge** | IoT device automation (lights, locks) | Future home expansion | Apache 2.0 |

---

## 7 · Component and Cost Summary

| **Category** | **Component / Software** | **Approx. Cost (USD)** | **Purpose / Rationale** |
|---------------|---------------------------|-----------------------:|--------------------------|
| Camera | [ESP32-CAM (OV2640)](https://a.co/d/1krDm7J) / IP Cam | $10 – 40 | Video capture |
| Server | Raspberry Pi 4 / NUC | $60 – 150 | Host web + storage |
| Storage | 256 GB SD / SSD | $25 – 50 | Recording retention |
| Router | [OpenWrt Router (Archer A7 / GL-iNet)](https://www.amazon.com/TP-Link-AC1750-SmartWiFi-Router/dp/B079JD7F7G/) | $60 – 90 | Network segmentation + SSID |
| Switch | 5-Port Gigabit | $20 – 40 | Local wired connectivity |
| OS / Middleware | Debian / Ubuntu + Python stack | Free | Core system software |
| VPN | Tailscale (WireGuard) | Free | Secure remote access |
| AI / Alerts | YOLO v8 + Firebase / AWS SNS | Free | Detection + notifications |
| Testing Tools | Wireshark / tcpdump / datagen / pytest | Free | Verification + QA |

**Estimated Total Cost:** ≈ **$200 – $350 USD**

---

## Resources
- [Ultralytics YOLO Documentation](https://docs.ultralytics.com/)  
- [Espressif ESP32 Documentation](https://www.espressif.com/en/products/socs/esp32)  
- [OpenWrt Project](https://openwrt.org/)  
- [Tailscale Setup Guide](https://tailscale.com/kb/)  
- [Firebase Cloud Messaging](https://firebase.google.com/docs/cloud-messaging)  
- [AWS SNS Mobile Push](https://docs.aws.amazon.com/sns/latest/dg/sns-mobile-push.html)
