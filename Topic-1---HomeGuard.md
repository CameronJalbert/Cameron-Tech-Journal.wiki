# HomeGuard+: A DIY Privacy-Focused Smart Surveillance System

## Problem Statement
Commercial home security systems are either expensive, cloud-dependent, or raise privacy concerns due to third-party access to video feeds. While DIY options exist, they often lack advanced features that provide real value beyond simple video monitoring. Homeowners need a cost-effective, private, and intelligent surveillance solution that enhances safety while maintaining full user control. **The problem is that affordable home surveillance solutions lack privacy-first intelligent features like stalker detection and facial recognition.**

## Proposed Solution
I will develop a DIY home surveillance system that runs entirely on a local server while being accessible from a smartphone. Beyond basic live streaming, the system will integrate **facial detection** and a custom **“stalker detection”** feature. The stalker detection algorithm will track and recognize repeated appearances of unknown faces at the doorstep, alerting the homeowner if the same unidentified individual returns multiple times. This creates a smarter and more proactive surveillance system compared to traditional setups.

## Scope
- Configure a local server (e.g., Raspberry Pi or small Linux server) to host and stream surveillance camera feeds.  
- Enable **secure mobile access** to the feed without relying on cloud services.  
- Implement **facial detection/recognition** to differentiate known household members from unknown individuals.  
- Build a **stalker detection feature** that logs and alerts repeated unknown faces, reducing false alarms.  

### Out of Scope
- I will not be developing a custom mobile app (instead using web access or lightweight tools).  
- I will not cover large-scale multi-camera AI surveillance — the project will focus on a single-household proof of concept.
- I will not be implementing a seamless AI facial detection across multiple cameras, rather a single doorbell camera.   

## References
- [OpenCV](https://opencv.org/) (for facial detection and recognition)  
- [Motion Project](https://motion-project.github.io/) (for motion detection)  
- [Raspberry Pi Documentation](https://www.raspberrypi.com/documentation/) (for DIY setup)  
- Szeliski, R. (2022). *Computer Vision: Algorithms and Applications.* Springer.  
- Blue Iris, ZoneMinder, Shinobi CCTV documentation  
