# Literature Review 


---
Several DIY and open-source camera / surveillance projects show how far the community has pushed low-cost buildouts of private video systems. However, none combine all the elements we want (privacy-first architecture, network isolation, cost optimization) in a unified, verifiable way. Below are some representative works:

---

### ESP32-CAM Video Streaming & Face Recognition Projects

 Many makers have demonstrated that the ESP32-CAM (with an OV2640 sensor) can stream video over Wi-Fi and perform basic face detection/recognition using lightweight models or the Espressif esp-who library.  For example, the esp32_cam_face_recognition project uses MQTT to communicate recognized face IDs and avoids full video streaming to save bandwidth and preserve privacy.  Such implementations show that face recognition is possible on constrained hardware, but they suffer from limitations: weak recognition accuracy, high false positives, limited storage, and often expose sensitive data because video or templates may be sent over the network. These projects prove capability, but not privacy assurance. They don’t enforce network zoning to prevent “camera leaks,” nor do they provide a strong system design for scalability, secure remote access, or costs across multiple devices.

---

### Raspberry Pi as Low-Cost Surveillance Camera Systems

 There are many tutorials and DIY builds using Raspberry Pi + camera modules to create an HD surveillance camera system.  These systems allow live viewing via a web interface and recording video when motion is detected. The more professional ones even enable remote viewing via port forwarding or VPN.  Their advantage is better reliability, more computing power, and the ability to run more sophisticated stacks (like motion, motionEye, or even OpenCV add-ons). But they typically don’t emphasize strong privacy controls or verifiable network isolation in their writeups. Many Pi projects assume trusted networks or cloud connectivity; they do not perform proof that camera traffic never leaks to the Internet, and often don’t include facial recognition features for known users. We will build on these by adding zoning rules and traffic validation.

---

### Open-Source NVR / AI-Integrated Systems (Frigate, ZoneMinder, Shinobi)

 Frigate is an NVR that is privacy-oriented: it performs object detection locally and avoids sending video to the cloud.  ZoneMinder is a mature open-source CCTV suite with wide camera support, multiple modes (monitoring, motion-triggered recording) and APIs.  Shinobi is a Node.js-based surveillance platform with plugins and flexibility.  These platforms provide strong backbones for camera streaming, recording, and event detection. Many hobbyists combine these with VLANs or firewall rules to reduce exposure.  While these systems are powerful, they do not inherently guarantee no WAN egress for camera zones, nor enforce a unified architecture for network isolation. They also often lack cost-first optimization for mass deployment at very low budgets.

---

### Open Firmware / IP Camera Hacks (OpenIPC, etc.)

 Projects like OpenIPC provide open-source firmware for many IP cameras, replacing opaque vendor firmware with something more transparent and controllable.  This helps reduce the unanticipated “phone-home” behavior of some cameras. But most such firmware hacks focus on stability, security patches, and control, not on system-wide verification or facial recognition features. Firmware-level modifications are valuable, but they don’t solve network architecture, remote access, or integrated features. They are often limited to patches/firmware fidelity, not full system design.


---

### What Makes This Different?

**Privacy-first network architecture:** 
* We’ll build a camera and server system behind VyOS zones, deny IoT to WAN, allow only controlled camera-to-server communication, and verify via packet captures and synthetic traffic that no camera data leaks outward.



**Cost optimization & scalability mindset:** 
* We’ll aim for deployments under a tight budget (e.g., using ESP32-CAM endpoints and a modest server) and document cost/performance trade-offs so future expansions (lights, locks, other IoT) can piggyback easily.


**Unified design:**
* Unlike fragmented DIY guides, we’ll deliver a single cohesive system: hardware, network zones, web interface, recognition, and privacy validation all working together.
---

**(TBD) Affordable facial recognition for relatives:**
* We’ll emphasize recognizing known household faces rather than general face detection, optimizing training and inference pipelines so recognition works reliably without expensive hardware.

---



## References
* ONVIF.  ONVIF profiles. [Link](https://www.onvif.org/profiles/)


* ONVIF.  Profiles, add-ons and specifications. [Link](https://www.onvif.org/profiles-add-ons-specifications/)


* motioneye-project. motionEyeWiki [GitHub Wiki](https://github.com/motioneye-project/motioneye/wiki)


* motioneye-project. motionEyeOS [OS GitHub Wiki](https://github.com/motioneye-project/motioneyeos/wiki)


* ZoneMinder. ZoneMinder—Home. [Link](https://zoneminder.com/)


* ZoneMinder Docs. Getting started. [Link](https://zoneminder.readthedocs.io/en/latest/userguide/gettingstarted.html)


* ZoneMinder. [Github](https://github.com/ZoneMinder/zoneminder) 

* Shinobi Systems. [Official Site](https://shinobi.video/)


* Shinobi Systems. News / guides (RTSP/ONVIF notes). [Link](https://shinobi.video/news)


* Shinobi Systems.  Mobile apps overview. [Link](https://shinobi.video/mobile)


* Frigate. Documentation: Introduction. [Link](https://docs.frigate.video/)


* Frigate. Frigate (project site). [Link](https://frigate.video/)


* Blake Blackshear. frigate (GitHub repo). [Link](https://github.com/blakeblackshear/frigate)


* Espressif Systems. ESP8266—Wi-Fi MCU (product page). [Link](https://www.espressif.com/en/products/socs/esp8266)


* Espressif Systems. ESP32—Wi-Fi & Bluetooth SoC (product page). [Link](https://www.espressif.com/en/products/socs/esp32) 


* Espressif Systems. Modules catalog (ESP32-C3 WROOM-02U, etc.). [Link](https://www.espressif.com/en/products/modules)


* Espressif & community. ESP-WHO: Face detection & recognition framework. [Github](https://github.com/espressif/esp-who)


* Espressif. ESP-WHO overview / ESP-EYE. [Link](https://www.espressif.com/en/products/devkits/esp-eye/overview)


* Espressif Docs. ESP-IDF libraries & frameworks (ESP-WHO reference). [Link](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/libraries-and-frameworks/libs-frameworks.html)


* Random Nerd Tutorials. ESP32-CAM video streaming and face recognition with Arduino IDE. [Link](https://randomnerdtutorials.com/esp32-cam-video-streaming-face-recognition-arduino-ide/)


* klumw. esp32_cam_face_recognition. [Github](https://github.com/klumw/esp32_cam_face_recognition)


* VyOS Docs. Zone-policy example (1.5.x). [Link](https://docs.vyos.io/en/latest/configexamples/zone-policy.html) 

* VyOS Docs. Zone-based firewall (1.5.x). [Link](https://docs.vyos.io/en/latest/configuration/firewall/zone.html)


* VyOS Docs. Firewall configuration (1.5.x). [Link](https://docs.vyos.io/en/latest/configuration/firewall/) 


* AP News. FTC sends .6 million in refunds to Ring customers as part of video privacy settlement. [Link](https://apnews.com/article/658a3bae14c4744cf449932099dc4404)


* Lifewire.  Eufy security cameras reportedly sending private video to cloud without consent. [Link](https://www.lifewire.com/eufy-security-cameras-reportedly-sending-private-video-to-cloud-without-consent-6833714)