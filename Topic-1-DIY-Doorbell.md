## DIY Local Doorbell Security System — Idea & Design

### Problem area / high-level goal
Commercial doorbell cameras are popular but almost all rely on vendor cloud storage (Ring, Nest, etc.), raising privacy concerns and recurring subscription costs. The goal of this project is to design and prototype a **local-only, DIY doorbell surveillance system** that:  
- Streams video from a doorbell camera to a local server.  
- Keeps all data on-premises but allows secure remote access.  
- Demonstrates zoning and isolation using a VyOS firewall.  

This ensures homeowners maintain **privacy and ownership** of their surveillance data.

---

## Scope (what this project will / will not cover)
**In scope**
- Determine and document **hardware requirements** (Raspberry Pi, IP camera, doorbell button integration).  
- Build a small **IoT network**:  
  - Local server for streaming + storage.  
  - Client (doorbell camera).  
  - User device (mobile/laptop browser access).  
- Use **VyOS** to isolate the IoT subnet while allowing controlled external access.  
- Run tests (e.g., using `datagen`) to confirm data remains local-only.  
- Basic web interface for video viewing and notifications.  
- Evaluate performance and privacy implications of the local-only approach.  

**Out of scope (for initial prototype)**
- Full **facial recognition AI** (may be future work).  
- Full production mobile app — prototype will use browser-based access.  
- Multi-household scaling.  

---

## Key research questions
1. **Hardware**  
   - What affordable cameras (USB, IP, or Pi-compatible) are best for doorbell use?  
   - What storage and compute hardware is necessary for live streaming + storage (e.g., Raspberry Pi 4, NUC, small Linux server)?  

2. **Networking & privacy**  
   - How to construct an **isolated IoT subnet** in VyOS? (zoning rules for LAN ↔ DMZ ↔ WAN).  
   - How to enable **remote viewing** without exposing full LAN (VPN? reverse proxy? SSL tunneling?).  
   - What firewall rules prove that feeds are only accessible to authorized devices?  

3. **Testing for data locality**  
   - How to generate and monitor network traffic (e.g., `tcpdump`, `datagen`) to confirm video streams remain local?  
   - How to simulate external attacks or misconfigurations and show why zoning matters?  

4. **Web development**  
   - How to provide browser-based access? Options: Flask/Django app, Node.js, or MotionEye-like dashboard.  
   - How to implement authentication for remote login?  

---

## How to obtain data & test video streams
- Use a **low-cost IP camera** or USB camera connected to Raspberry Pi.  
- Use `ffmpeg` or Motion to generate test video feeds.  
- Use synthetic `datagen` traffic to stress-test server while verifying traffic locality in Wireshark/tcpdump.  
- Simulate multiple users streaming video for performance measurement.  

---

## How to structure the IoT network
- **Subnet design:**  
  - `IoT Zone` = doorbell camera(s)  
  - `Server Zone` = Raspberry Pi/NUC hosting video server  
  - `LAN Zone` = user devices (phones, laptops)  
  - `WAN Zone` = Internet  
- **VyOS firewall rules:**  
  - Only allow IoT → Server traffic on defined ports.  
  - Deny IoT → WAN (prevent cameras from phoning home).  
  - Allow authenticated user VPN/HTTPS access to Server from WAN.  

---

## Web interface features
- Minimal web dashboard accessible at `https://localserver:port`.  
- Live video feed + snapshot history.  
- User authentication (basic or token-based).  
- Optional notifications (browser push or email) when motion is detected.  

---

## Evaluation & success criteria
- **Functionality:** Doorbell camera streams reliably to local server.  
- **Privacy:** No IoT device traffic leaks to WAN (verified with packet captures).  
- **Accessibility:** Secure user access from LAN and optionally via WAN with VPN/reverse proxy.  
- **Performance:** Feed latency under ~10 seconds for local access.  

---

## Risks & mitigations
- **Risk:** Camera requires vendor cloud.  
  - *Mitigation:* Choose ONVIF-compatible IP cameras or Pi cameras with open streaming support.  
- **Risk:** WAN exposure introduces vulnerabilities.  
  - *Mitigation:* Use VPN (WireGuard/OpenVPN/TaleScale) or HTTPS reverse proxy with TLS.  
- **Risk:** Resource constraints on Pi.  
  - *Mitigation:* Use NUC or optimize with lower resolution/bitrate.  

---

## References & tools
- [Motion Project](https://motion-project.github.io/)  
- [ZoneMinder](https://zoneminder.com/)  
- [Shinobi CCTV](https://shinobi.video/)  
- [Raspberry Pi Documentation](https://www.raspberrypi.com/documentation/)  
- [VyOS Documentation](https://docs.vyos.io/)  
- [Datagen](https://github.com/datagenio) for synthetic traffic testing  
- NIST IoT Cybersecurity Guidance
