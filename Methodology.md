
<h1>Methodology</h1>
<h2><strong>Part 1 – Environment &amp; Router Setup</strong></h2>
<h3><strong>Overview</strong></h3>
<p>The environment is built around an <strong>OpenWRT-based router</strong> that acts as the central controller for all network segmentation and device management.<br>
The goal of this stage is to establish the foundation of the network topology, ensure isolated communication between zones, and prepare for external secure access using <strong>Tailscale</strong>.</p>
<hr>
<h3><strong>1. Hardware Preparation</strong></h3>

Component | Description
-- | --
Router | Stand-alone consumer router flashed with OpenWRT (stable build)
Server | Windows 10/11 Pro machine hosting HomeGuard+ services
Camera Module | IP camera / Doorbell unit (local LAN)
Client | Smartphone / Laptop for Tailscale access


<hr>
<h3><strong>2. Assign Static IP</strong></h3>
<p>Run in PowerShell (Admin):</p>
<pre><code class="language-powershell">New-NetIPAddress -InterfaceAlias "Ethernet" -IPAddress 192.168.30.10 -PrefixLength 24 -DefaultGateway 192.168.30.1
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses 192.168.30.1
</code></pre>
<p>Confirm:</p>
<pre><code class="language-powershell">Get-NetIPAddress
</code></pre>
<hr>
<h3><strong>3. Enable Remote Management &amp; Firewall Rules</strong></h3>
<pre><code class="language-powershell">Enable-PSRemoting -Force
Set-NetFirewallRule -DisplayGroup "Windows Remote Management" -Enabled True
Set-NetFirewallRule -DisplayGroup "File and Printer Sharing" -Enabled True
</code></pre>
<hr>
<h3><strong>4. Install Tailscale on Windows</strong></h3>
<pre><code class="language-powershell">msiexec /i https://pkgs.tailscale.com/stable/tailscale-setup-latest.msi /qn
tailscale up --authkey &lt;AUTH_KEY&gt; --hostname HomeGuard-Server
</code></pre>
<p>Confirm connectivity with:</p>
<pre><code class="language-powershell">tailscale status
</code></pre>
<hr>
<h3><strong>5. Create Directories for System Logs and Footage</strong></h3>
<pre><code class="language-powershell">New-Item -ItemType Directory -Force -Path "C:\HomeGuard\logs"
New-Item -ItemType Directory -Force -Path "C:\HomeGuard\footage"
</code></pre>
<hr>
<h3><strong>6. Configure SMB Share (Optional)</strong></h3>
<p>To share camera footage to local clients securely within LAN:</p>
<pre><code class="language-powershell">New-SmbShare -Name "Footage" -Path "C:\HomeGuard\footage" -FullAccess "Administrators"
</code></pre>
<p>Verify access from a LAN host:</p>
<pre><code class="language-bash">\\192.168.10.10\Footage
</code></pre>
<hr>
<h3><strong>7. Install Supporting Packages</strong></h3>
<pre><code class="language-powershell">winget install --id=Python.Python.3.11 -e
pip install flask opencv-python numpy
</code></pre>
<p><em>(Python will later host the local API for camera feed handling.)</em></p>
<hr>
<h3><strong>8. System Harden and Back Up</strong></h3>
<pre><code class="language-powershell">Set-ExecutionPolicy RemoteSigned -Force
reg add "HKLM\SOFTWARE\Policies\Microsoft\Windows Defender" /v DisableAntiSpyware /t REG_DWORD /d 0 /f
sfc /scannow
</code></pre>
<p>Create a system restore point via Control Panel or:</p>
<pre><code class="language-powershell">Checkpoint-Computer -Description "Pre-HomeGuard Setup"
</code></pre>
<hr>
<h3><strong>9. Verification</strong></h3>
<p>Take screenshots of:</p>
<ul>
<li>
<p>Static IP settings</p>
</li>
<li>
<p>PowerShell outputs</p>
</li>
<li>
<p>Tailscale connection from Windows side</p>
</li>
<li>
<p>Directory structure</p>
</li>
</ul>
<hr>
<h2><strong>Part 3 – Camera Integration</strong></h2>
<hr>
<h3><strong>Overview</strong></h3>
<p>At this stage, the physical doorbell camera and sensor are connected to the network, validated for connectivity, and linked to the HomeGuard+ server for event capture and analysis.<br>
Only the server should access the camera via firewall rules.</p>
<hr>
<h3><strong>1. Connect Camera to Network</strong></h3>
<p>Assign the camera a static IP in the <code inline="">192.168.20.0/24</code> range:</p>
<pre><code class="language-bash"># Camera web UI (example)
IP: 192.168.20.2
Subnet: 255.255.255.0
Gateway: 192.168.20.1
DNS: 192.168.20.1
</code></pre>
<hr>
<h3><strong>2. Verify Connectivity from Server</strong></h3>
<pre><code class="language-powershell">Test-Connection 192.168.20.2 -Count 4
</code></pre>
<hr>
<h3><strong>3. Local Web Access Verification</strong></h3>
<p>From the server’s browser:</p>
<pre><code>http://192.168.20.2
</code></pre>
<p>Ensure the camera dashboard loads.</p>
<hr>
<h3><strong>4. Create Connection Script on Server</strong></h3>
<p><code inline="">C:\HomeGuard\camera_connect.ps1</code></p>
<pre><code class="language-powershell">$cameraIP = "192.168.20.2"
$test = Test-Connection -ComputerName $cameraIP -Count 1 -Quiet
if ($test) {
    Write-Host "Camera reachable at $cameraIP"
} else {
    Write-Host "Camera not reachable!"
}
</code></pre>
<p>Run:</p>
<pre><code class="language-powershell">.\camera_connect.ps1
</code></pre>
<hr>
<h3><strong>5. Integrate with Python Feed Handler</strong></h3>
<p><code inline="">C:\HomeGuard\feed_server.py</code></p>
<pre><code class="language-python">import cv2
from flask import Flask, Response

app = Flask(__name__)

def gen_frames():
    cam = cv2.VideoCapture("rtsp://192.168.20.2:554/stream")
    while True:
        success, frame = cam.read()
        if not success:
            break
        else:
            ret, buffer = cv2.imencode('.jpg', frame)
            frame = buffer.tobytes()
            yield (b'--frame\r\n'
                   b'Content-Type: image/jpeg\r\n\r\n' + frame + b'\r\n')

@app.route('/video_feed')
def video_feed():
    return Response(gen_frames(),
                    mimetype='multipart/x-mixed-replace; boundary=frame')

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=8080)
</code></pre>
<p>Run:</p>
<pre><code class="language-powershell">python C:\HomeGuard\feed_server.py
</code></pre>
<hr>
<h3><strong>6. Verify Feed</strong></h3>
<p>Access from local client:</p>
<pre><code>http://192.168.30.10:8080/video_feed
</code></pre>
<p>You should see the live doorbell feed streaming directly through the local server.</p>
<hr>
<h3><strong>7. Security Checks</strong></h3>
<ul>
<li>
<p>Only MGMT and LAN zones should access port 8080.</p>
</li>
<li>
<p>CAMERA zone cannot initiate connections outbound.</p>
</li>
<li>
<p>Apply new firewall rules if necessary:</p>
</li>
</ul>
<pre><code class="language-bash">uci add firewall rule
uci set firewall.@rule[-1].src='lan'
uci set firewall.@rule[-1].dest='mgmt'
uci set firewall.@rule[-1].dest_port='8080'
uci set firewall.@rule[-1].proto='tcp'
uci set firewall.@rule[-1].target='ACCEPT'
uci commit firewall
/etc/init.d/firewall restart
</code></pre>
<hr>
<h3><strong>8. Verification</strong></h3>
<p>Take screenshots of:</p>
<ul>
<li>
<p>Camera web UI</p>
</li>
<li>
<p>Ping result</p>
</li>
<li>
<p>Python feed stream</p>
</li>
</ul>
<hr>
<h2><strong>Part 4 – Local Processing &amp; Event Storage</strong></h2>
<hr>
<h3><strong>Overview</strong></h3>
<p>In this stage, HomeGuard+ is expanded to handle automated event storage, timestamped motion detection, and data retention policy enforcement on the Windows server.</p>
<hr>
<h3><strong>1. Create Python Service for Motion Detection</strong></h3>
<p><code inline="">C:\HomeGuard\motion_detect.py</code></p>
<pre><code class="language-python">import cv2
import datetime
import os

camera = cv2.VideoCapture("rtsp://192.168.20.2:554/stream")
fgbg = cv2.createBackgroundSubtractorMOG2()
output_dir = r"C:\HomeGuard\footage"

while True:
    ret, frame = camera.read()
    if not ret:
        break
    fgmask = fgbg.apply(frame)
    count = cv2.countNonZero(fgmask)
    if count &gt; 5000:
        timestamp = datetime.datetime.now().strftime("%Y%m%d_%H%M%S")
        filename = os.path.join(output_dir, f"motion_{timestamp}.jpg")
        cv2.imwrite(filename, frame)
</code></pre>
<hr>
<h3><strong>2. Schedule as a Windows Task</strong></h3>
<pre><code class="language-powershell">$Action = New-ScheduledTaskAction -Execute "python.exe" -Argument "C:\HomeGuard\motion_detect.py"
$Trigger = New-ScheduledTaskTrigger -AtStartup
Register-ScheduledTask -Action $Action -Trigger $Trigger -TaskName "HomeGuardMotion" -Description "Start HomeGuard+ motion detector on boot"
</code></pre>
<hr>
<h3><strong>3. Logging System</strong></h3>
<pre><code class="language-powershell">$logPath = "C:\HomeGuard\logs\events.log"
function Write-Event($Message) {
    $Time = Get-Date -Format "yyyy-MM-dd HH:mm:ss"
    Add-Content -Path $logPath -Value "$Time : $Message"
}

Write-Event "Motion detection initialized"
</code></pre>
<hr>
<h3><strong>4. Data Retention</strong></h3>
<p>Purge footage older than 30 days:</p>
<pre><code class="language-powershell">Get-ChildItem "C:\HomeGuard\footage" | Where-Object { $_.LastWriteTime -lt (Get-Date).AddDays(-30) } | Remove-Item -Force
</code></pre>
<hr>
<h3><strong>5. Remote Access Testing</strong></h3>
<p>From external device via Tailscale:</p>
<pre><code>http://homeguard-server.tailnet-name.ts.net:8080/video_feed
</code></pre>
<p>Confirm that the feed is encrypted and tunnelled.</p>
<hr>
<h3><strong>6. Verification</strong></h3>
<p>Take screenshots of:</p>
<ul>
<li>
<p>Windows Task Scheduler entry</p>
</li>
<li>
<p>Log file entries</p>
</li>
<li>
<p>Footage directory populated with motion events</p>
</li>
</ul>
<hr>
</body>
</html>

---

## **Part 5 – AI Detection & Notification System**

---

### **Overview**

In this stage, HomeGuard+ integrates lightweight **AI-based object recognition** to identify people or movement of interest.
The detection logic runs locally using **OpenCV + pre-trained models (Haar cascades)** and pushes notifications to authorized devices through **Flask Webhooks or Tailscale relay endpoints**.

---

### **1. Install Dependencies**

```powershell
pip install opencv-python numpy imutils flask requests
```

---

### **2. Create AI Detection Script**

`C:\HomeGuard\ai_detect.py`

```python
import cv2
import datetime
import os
import requests

camera = cv2.VideoCapture("rtsp://192.168.20.2:554/stream")
face_cascade = cv2.CascadeClassifier(cv2.data.haarcascades + 'haarcascade_frontalface_default.xml')
output_dir = r"C:\HomeGuard\footage"
webhook_url = "http://192.168.30.10:5000/alert"

while True:
    ret, frame = camera.read()
    if not ret:
        break
    gray = cv2.cvtColor(frame, cv2.COLOR_BGR2GRAY)
    faces = face_cascade.detectMultiScale(gray, 1.3, 5)

    if len(faces) > 0:
        timestamp = datetime.datetime.now().strftime("%Y%m%d_%H%M%S")
        filename = os.path.join(output_dir, f"detected_{timestamp}.jpg")
        cv2.imwrite(filename, frame)
        requests.post(webhook_url, json={"event": "Face Detected", "time": timestamp, "file": filename})
```

---

### **3. Create Flask Webhook Receiver**

`C:\HomeGuard\alert_server.py`

```python
from flask import Flask, request
import logging
import datetime

app = Flask(__name__)
logging.basicConfig(filename=r"C:\HomeGuard\logs\alerts.log", level=logging.INFO)

@app.route('/alert', methods=['POST'])
def alert():
    data = request.json
    timestamp = datetime.datetime.now().strftime("%Y-%m-%d %H:%M:%S")
    event = data.get("event")
    file = data.get("file")
    log_entry = f"{timestamp} - {event} - {file}"
    logging.info(log_entry)
    print(f"ALERT RECEIVED: {log_entry}")
    return "ACK", 200

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000)
```

---

### **4. Test Locally**

Run both scripts:

```powershell
python C:\HomeGuard\alert_server.py
python C:\HomeGuard\ai_detect.py
```

Expected Output:

* `detected_*.jpg` files saved in `footage/`
* Entries in `alerts.log`
* Console message confirming detection

---

### **5. Notification Extension**

Add webhook integration with a Discord or email relay (optional):

```python
requests.post(
  "https://discord.com/api/webhooks/<webhook_id>/<token>",
  json={"content": f"🚨 Motion Detected at {timestamp}! See {filename}"}
)
```

---

### **6. Firewall Adjustments**

Allow internal Flask webhook port (5000) between server and AI detection script (localhost or MGMT zone).

```bash
uci add firewall rule
uci set firewall.@rule[-1].src='mgmt'
uci set firewall.@rule[-1].dest_port='5000'
uci set firewall.@rule[-1].proto='tcp'
uci set firewall.@rule[-1].target='ACCEPT'
uci commit firewall
/etc/init.d/firewall restart
```

---

### **7. Verification**

Take screenshots of:

* Webhook server console output
* Saved detection images
* Alerts log file entries

---

## **Part 6 – Web Dashboard Interface**

---

### **Overview**

The web dashboard provides a unified view of logs, camera feeds, and alerts, accessible only through LAN or Tailscale-secured connections.
This dashboard uses **Flask + Bootstrap** to present event summaries and live camera streams.

---

### **1. Install Flask Dashboard Packages**

```powershell
pip install flask flask_socketio jinja2
```

---

### **2. Directory Layout**

```
C:\HomeGuard\web\
│
├── static\
│   └── styles.css
├── templates\
│   └── index.html
└── app.py
```

---

### **3. HTML Template**

`C:\HomeGuard\web\templates\index.html`

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>HomeGuard+ Dashboard</title>
    <link rel="stylesheet" href="{{ url_for('static', filename='styles.css') }}">
</head>
<body>
    <h1>🏠 HomeGuard+ Dashboard</h1>
    <div class="feed">
        <h3>Live Feed</h3>
        <img src="{{ url_for('video_feed') }}" width="640" height="480">
    </div>

    <div class="alerts">
        <h3>Recent Alerts</h3>
        <ul>
            {% for alert in alerts %}
                <li>{{ alert }}</li>
            {% endfor %}
        </ul>
    </div>
</body>
</html>
```

---

### **4. Backend Server**

`C:\HomeGuard\web\app.py`

```python
from flask import Flask, render_template, Response
import cv2
import os

app = Flask(__name__)
camera = cv2.VideoCapture("rtsp://192.168.20.2:554/stream")

def gen_frames():
    while True:
        success, frame = camera.read()
        if not success:
            break
        else:
            ret, buffer = cv2.imencode('.jpg', frame)
            frame = buffer.tobytes()
            yield (b'--frame\r\n'
                   b'Content-Type: image/jpeg\r\n\r\n' + frame + b'\r\n')

@app.route('/')
def index():
    with open(r"C:\HomeGuard\logs\alerts.log", "r") as f:
        alerts = f.readlines()[-10:]
    return render_template('index.html', alerts=alerts)

@app.route('/video_feed')
def video_feed():
    return Response(gen_frames(), mimetype='multipart/x-mixed-replace; boundary=frame')

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=8080)
```

---

### **5. Web Access**

Visit:

```
http://192.168.30.10:8080/
```

Features:

* Real-time video stream
* Recent alerts pulled from log file
* Minimalistic UI with Bootstrap styling

---

### **6. CSS Styling**

`C:\HomeGuard\web\static\styles.css`

```css
body {
    background-color: #101010;
    color: #e0e0e0;
    font-family: Consolas, monospace;
    padding: 20px;
}
h1, h3 {
    color: #00ffc8;
}
.feed, .alerts {
    margin-top: 30px;
    border: 2px solid #00ffc8;
    padding: 15px;
    border-radius: 12px;
}
ul {
    list-style-type: none;
    padding: 0;
}
```

---

### **7. Service Integration**

Run the dashboard persistently using **NSSM** or a scheduled PowerShell job.

```powershell
nssm install HomeGuardWeb "python.exe" "C:\HomeGuard\web\app.py"
nssm start HomeGuardWeb
```

---

### **8. Verification**

Take screenshots of:

* Live Dashboard UI
* Alerts list populated
* Service running via NSSM

---

## **Part 7 – System Backup & Monitoring**

---

### **Overview**

This phase focuses on **automated data backups**, **system integrity monitoring**, and **resource tracking** to maintain operational reliability.

---

### **1. Backup Script**

`C:\HomeGuard\backup.ps1`

```powershell
$source = "C:\HomeGuard"
$destination = "D:\Backups\HomeGuard_$(Get-Date -Format yyyyMMdd)"
Copy-Item $source -Destination $destination -Recurse -Force
Write-Host "Backup completed: $destination"
```

---

### **2. Automate Backup Task**

```powershell
$Action = New-ScheduledTaskAction -Execute "powershell.exe" -Argument "-File C:\HomeGuard\backup.ps1"
$Trigger = New-ScheduledTaskTrigger -Daily -At "03:00AM"
Register-ScheduledTask -Action $Action -Trigger $Trigger -TaskName "HomeGuardBackup"
```

---

### **3. Health Monitor**

Install **Glances** for live resource tracking:

```powershell
pip install glances
glances
```

Or generate periodic reports:

```powershell
Get-Process | Sort-Object CPU -Descending | Select-Object -First 10 | Out-File "C:\HomeGuard\logs\system_usage.txt"
```

---

### **4. Integrity Check**

Add hash verification to detect tampering:

```powershell
Get-FileHash "C:\HomeGuard\motion_detect.py" | Out-File "C:\HomeGuard\logs\hashes.txt"
```

---

### **5. Remote Log Sync (Optional)**

```powershell
robocopy "C:\HomeGuard\logs" "\\192.168.30.15\HomeGuardLogs" /MIR
```

---

### **6. Verification**

Take screenshots of:

* Task Scheduler entries
* Backup directory created
* Hash comparison logs

---

## **Part 8 – Testing & Validation**

---

### **Overview**

This phase validates all implemented HomeGuard+ functionalities before full deployment.
Each subsystem (camera, server, AI detection, and dashboard) must pass isolated and integrated tests.

---

### **1. Network Validation**

```bash
ping 192.168.10.1        # LAN gateway
ping 192.168.20.1        # CAMERA gateway
ping 192.168.30.10       # Server
tailscale status          # External VPN tunnel check
```

---

### **2. Camera Feed Test**

```bash
curl http://192.168.30.10:8080/video_feed --output test_stream.jpg
```

Confirm that an image snapshot downloads successfully.

---

### **3. AI Event Detection**

Wave a hand in front of the camera to trigger detection.
Confirm:

* `detected_*.jpg` generated
* `alerts.log` updated
* Notification webhook triggered

---

### **4. Web Dashboard Check**

Access the dashboard through:

```
http://homeguard-server.tailnet-name.ts.net/
```

Confirm:

* Live feed visible
* Alerts populated in list
* Responsiveness under load

---

### **5. Security Verification**

Validate that:

* CAMERA zone cannot access LAN or MGMT
* Only authorized Tailscale devices reach the dashboard
* All ports except 5000/8080 (internal) are blocked

Use `nmap` from a client system:

```bash
nmap -sS 192.168.30.10
```

Expected open ports:

```
5000/tcp open  http
8080/tcp open  http-alt
```

---

### **6. Log Review**

Confirm motion and AI detections are recorded properly:

```powershell
Get-Content "C:\HomeGuard\logs\alerts.log" -Tail 10
Get-Content "C:\HomeGuard\logs\events.log" -Tail 10
```

---

### **7. Performance Benchmark**

Monitor CPU, memory, and network load while streaming and detecting:

```powershell
Get-Counter '\Processor(_Total)\% Processor Time'
Get-Counter '\Memory\Available MBytes'
```

---

### **8. Final System Snapshot**

Create a VM snapshot or full disk image backup of the configured HomeGuard+ environment for rollback and replication.

```powershell
wbadmin start backup -backupTarget:D: -include:C: -quiet
```
<html>
<body>
<!--StartFragment--><html><head></head><body><hr>
<h2><strong>Part 9 – Documentation &amp; User Configuration</strong></h2>
<hr>
<h3><strong>Overview</strong></h3>
<p>This stage finalizes the system by providing clear operational documentation, user configuration files, and reproducible deployment templates.<br>
Every step should allow another operator to rebuild the HomeGuard+ system from scratch without reinterpreting intent.</p>
<hr>
<h3><strong>1. Directory Structure (Final Layout)</strong></h3>
<pre><code class="language-plaintext">C:\HomeGuard\
│
├── footage\                 # Captured images and recordings
├── logs\                    # System, alert, and event logs
│   ├── alerts.log
│   ├── events.log
│   ├── hashes.txt
│   └── system_usage.txt
│
├── web\                     # Web dashboard
│   ├── templates\
│   ├── static\
│   └── app.py
│
├── ai_detect.py             # AI-based motion/face detection
├── motion_detect.py         # Raw motion-based capture
├── feed_server.py           # Video feed relay
├── alert_server.py          # Webhook endpoint
├── camera_connect.ps1       # Connectivity test script
├── backup.ps1               # Backup automation
└── config\                  # Optional future configuration files
</code></pre>
<hr>
<h3><strong>2. Documentation Templates</strong></h3>
<p><code inline="">C:\HomeGuard\docs\setup.md</code></p>
<pre><code class="language-markdown"># HomeGuard+ Setup Documentation

## Overview
HomeGuard+ is a local-first, privacy-focused smart doorbell system designed for offline use with optional VPN-based external access via Tailscale.

## Network Zones
| Zone | Purpose | Subnet |
|------|----------|--------|
| LAN | Trusted clients | 192.168.10.0/24 |
| CAMERA | IoT devices | 192.168.20.0/24 |
| MGMT | Admin and storage | 192.168.30.0/24 |

## Required Software
- OpenWRT Router (stable)
- Python 3.11
- Tailscale
- Flask
- OpenCV
- Windows 10 Pro
</code></pre>
<hr>
<h3><strong>3. Configuration Export</strong></h3>
<p><strong>Router Configuration Export</strong></p>
<pre><code class="language-bash">uci export &gt; /etc/config/homeguard_backup
scp root@192.168.1.1:/etc/config/homeguard_backup C:\HomeGuard\config\
</code></pre>
<p><strong>Windows Configuration Backup</strong></p>
<pre><code class="language-powershell">Export-ScheduledTask -TaskName "HomeGuardMotion" | Out-File "C:\HomeGuard\config\HomeGuardMotion.xml"
Export-ScheduledTask -TaskName "HomeGuardBackup" | Out-File "C:\HomeGuard\config\HomeGuardBackup.xml"
</code></pre>
<hr>
<h3><strong>4. Maintenance Guide</strong></h3>
<p><code inline="">C:\HomeGuard\docs\maintenance.md</code></p>
<pre><code class="language-markdown"># Maintenance Tasks

## Weekly Tasks
- Review alert and event logs.
- Verify camera connectivity.
- Check for available Windows updates.

## Monthly Tasks
- Validate hash signatures in `hashes.txt`.
- Verify backup completion and file integrity.
- Purge footage older than 30 days.

## Emergency Tasks
- Use restore point "Pre-HomeGuard Setup" for rollback.
- Check Tailscale connectivity before remote troubleshooting.
</code></pre>
<hr>
<h3><strong>5. Operator Commands Summary</strong></h3>

Function | Command | Notes
-- | -- | --
Check AI detection status | python C:\HomeGuard\ai_detect.py | Runs continuous detection loop
Start dashboard | python C:\HomeGuard\web\app.py | Local + VPN web interface
Backup system | C:\HomeGuard\backup.ps1 | Manual run outside schedule
Verify logs | Get-Content C:\HomeGuard\logs\alerts.log -Tail 10 | Recent detections
Test camera | .\camera_connect.ps1 | Basic reachability
Restart web service | nssm restart HomeGuardWeb | Service control


<hr>
<h3><strong>7. System Retirement and Data Sanitization</strong></h3>
<p>Upon end-of-life:</p>
<pre><code class="language-powershell">cipher /w:C:\
Remove-Item C:\HomeGuard -Recurse -Force
</code></pre>
<p>Ensure:</p>
<ul>
<li>
<p>Backups are wiped.</p>
</li>
<li>
<p>Tailscale keys revoked.</p>
</li>
<li>
<p>Router configs reset to factory state.</p>
</li>
</ul>
<hr>
<blockquote>
</blockquote>
<hr>
</body>
</html>
