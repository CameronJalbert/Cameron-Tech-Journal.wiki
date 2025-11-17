
# Part 1 – Windows Server Base Setup

> Goal: Prepare the Windows 10/11 Pro machine that will run all HomeGuard+ services (camera feed relay, motion/AI detection, dashboard, backups).

---

## Step 1 – Confirm OS and Permissions

1. Log into the Windows machine that will act as the **HomeGuard+ Server**.
2. Confirm the OS is **Windows 10/11 Pro (64-bit)**.
3. Make sure you are using an **Administrator** account.
4. Create a working folder:
   ```powershell
   New-Item -ItemType Directory -Force -Path "C:\HomeGuard"


📸 Screenshot: `Settings → System → About` showing Windows edition and system type.

---

## Step 2 – Configure Static IP on Server

1. Open **PowerShell as Administrator**:

   * Start Menu → type `powershell` → right-click **Windows PowerShell** → **Run as administrator**.
2. Set the IPv4 address, gateway, and mask:

   ```powershell
   New-NetIPAddress -InterfaceAlias "Ethernet" -IPAddress 192.168.30.10 -PrefixLength 24 -DefaultGateway 192.168.30.1
   ```
3. Set the DNS server to the router:

   ```powershell
   Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses 192.168.30.1
   ```
4. Verify the configuration:

   ```powershell
   Get-NetIPAddress
   ```

✅ Expected: An entry for `Ethernet` showing `192.168.30.10/24` with gateway `192.168.30.1`.

📸 Screenshot:

* Control Panel → Network and Internet → Network and Sharing Center → **Change adapter settings** → `Ethernet` → **Properties → IPv4** showing static config,
* or `Get-NetIPAddress` output.

---

## Step 3 – Enable Remote Management & Required Firewall Rules

1. Enable PowerShell remoting:

   ```powershell
   Enable-PSRemoting -Force
   ```
2. Enable Windows Remote Management firewall group:

   ```powershell
   Set-NetFirewallRule -DisplayGroup "Windows Remote Management" -Enabled True
   ```
3. Enable File and Printer Sharing (for SMB share later):

   ```powershell
   Set-NetFirewallRule -DisplayGroup "File and Printer Sharing" -Enabled True
   ```

✅ Expected: No errors returned; commands complete silently.

📸 Screenshot: Windows Defender Firewall → **Allow an app or feature through Windows Defender Firewall** showing **Windows Remote Management** and **File and Printer Sharing** allowed.

---

## Step 4 – Install Tailscale on Windows

1. In an elevated PowerShell window, install Tailscale:

   ```powershell
   msiexec /i https://pkgs.tailscale.com/stable/tailscale-setup-latest.msi /qn
   ```
2. After installation, bring up Tailscale with your auth key:

   ```powershell
   tailscale up --authkey <AUTH_KEY> --hostname HomeGuard-Server
   ```

   * Replace `<AUTH_KEY>` with your actual reusable or ephemeral auth key from the Tailscale admin console.
3. Verify Tailscale status:

   ```powershell
   tailscale status
   ```

✅ Expected: `tailscale status` lists this node as `HomeGuard-Server` and shows it as connected to your tailnet.

📸 Screenshot:

* Tailscale tray icon/menu showing “Connected”,
* `tailscale status` output.

---

## Step 5 – Create Base Directories for Logs and Footage

1. Create required directories on the C: drive:

   ```powershell
   New-Item -ItemType Directory -Force -Path "C:\HomeGuard\logs"
   New-Item -ItemType Directory -Force -Path "C:\HomeGuard\footage"
   ```
2. Verify:

   ```powershell
   Get-ChildItem "C:\HomeGuard"
   ```

✅ Expected: `logs` and `footage` folders exist under `C:\HomeGuard`.

📸 Screenshot: File Explorer showing `C:\HomeGuard\logs` and `C:\HomeGuard\footage`.

---

## Step 6 – Configure SMB Share for Footage (Optional)

1. Share the `footage` directory via SMB for local LAN viewing:

   ```powershell
   New-SmbShare -Name "Footage" -Path "C:\HomeGuard\footage" -FullAccess "Administrators"
   ```
2. From another LAN host (trusted client), open File Explorer and test:

   ```text
   \\192.168.30.10\Footage
   ```

   > If you prefer a different IP for your server on LAN, adjust the UNC path accordingly.

✅ Expected: You can open the `Footage` share and see (currently empty) directory contents.

📸 Screenshot: File Explorer from another machine showing `\\192.168.30.10\Footage`.

---

## Step 7 – Install Python and Required Packages

1. Install **Python 3.11** using `winget`:

   ```powershell
   winget install --id=Python.Python.3.11 -e
   ```
2. Close and reopen PowerShell so `python`/`pip` are in PATH.
3. Verify Python installation:

   ```powershell
   python --version
   pip --version
   ```
4. Install required Python packages:

   ```powershell
   pip install flask opencv-python numpy
   ```

✅ Expected:

* `python --version` reports 3.11.x
* `pip install` completes without error.

📸 Screenshot: PowerShell window showing successful Python version and package installation.

---

## Step 8 – Basic Hardening and Restore Point

1. Set PowerShell execution policy to allow local scripts:

   ```powershell
   Set-ExecutionPolicy RemoteSigned -Force
   ```
2. Ensure Windows Defender is enabled (this command enforces policy, does not disable it):

   ```powershell
   reg add "HKLM\SOFTWARE\Policies\Microsoft\Windows Defender" /v DisableAntiSpyware /t REG_DWORD /d 0 /f
   ```
3. Run a system file integrity check:

   ```powershell
   sfc /scannow
   ```

   > This may take several minutes.
4. Create a restore point:

   ```powershell
   Checkpoint-Computer -Description "Pre-HomeGuard Setup"
   ```

✅ Expected:

* `sfc /scannow` completes with either “Windows Resource Protection did not find any integrity violations” or issues that are fixed.
* `Checkpoint-Computer` finishes successfully.

📸 Screenshot:

* `sfc /scannow` completion,
* System Protection → System Restore → showing “Pre-HomeGuard Setup” restore point.

---

## Step 9 – Part 1 Verification Checklist

Confirm the following before moving on:

* [ ] Server has static IP `192.168.30.10` with gateway `192.168.30.1`.
* [ ] Tailscale is installed and `tailscale status` shows **HomeGuard-Server** connected.
* [ ] `C:\HomeGuard\logs` and `C:\HomeGuard\footage` exist.
* [ ] Optional SMB share `\\192.168.30.10\Footage` is accessible from a trusted LAN host.
* [ ] Python 3.11 and modules (`flask`, `opencv-python`, `numpy`) are installed.
* [ ] Restore point `Pre-HomeGuard Setup` exists.

📸 Required screenshots (for build doc evidence):

* Static IP configuration (GUI or `Get-NetIPAddress`).
* Tailscale `status` output.
* `C:\HomeGuard` directory view.
* Optional: `\\192.168.30.10\Footage` from another host.

---

# Part 3 – Camera Integration

> Goal: Connect the physical doorbell/IP camera to the CAMERA network, verify connectivity from the HomeGuard server, and expose a basic video feed service.

---

## Step 1 – Connect Camera to the CAMERA Network

1. Physically connect the camera to the **CAMERA VLAN / port** (per your switch/router config).
2. From a client on the same CAMERA network, browse to the camera’s default IP (check vendor docs; often something like `192.168.0.XXX`).
3. Log into the camera web UI with the default credentials (change password if prompted).
4. In the camera’s web UI, configure a static IP in the CAMERA subnet (example):

   * Navigate to: **Network** → **Basic / IPv4** (exact path depends on vendor).
   * Set:

     * IP address: `192.168.20.2`
     * Subnet mask: `255.255.255.0`
     * Gateway: `192.168.20.1`
     * DNS server: `192.168.20.1`
   * Save/apply settings and wait for the camera to reboot, if required.

✅ Expected: The camera now answers on `http://192.168.20.2`.

📸 Screenshot: Camera network settings page showing static IP `192.168.20.2`.

---

## Step 2 – Verify Connectivity from HomeGuard Server

1. From the HomeGuard server (PowerShell, as normal user or admin), run:

   ```powershell
   Test-Connection 192.168.20.2 -Count 4
   ```
2. Confirm 4 successful replies.

✅ Expected: `PingSucceeded` is `True` four times.

📸 Screenshot: `Test-Connection` output.

---

## Step 3 – Verify Camera Web UI from Server

1. On the HomeGuard server, open a web browser (Edge/Chrome).
2. In the address bar, enter:

   ```text
   http://192.168.20.2
   ```
3. Log in if prompted and verify live preview / status page loads.

✅ Expected: Camera dashboard loads without errors.

📸 Screenshot: Camera web UI (main status/preview page).

---

## Step 4 – Create Camera Connectivity Test Script

1. On the HomeGuard server, create a PowerShell script file:

   * Open **Notepad**.
   * Paste the following:

     ```powershell
     $cameraIP = "192.168.20.2"
     $test = Test-Connection -ComputerName $cameraIP -Count 1 -Quiet
     if ($test) {
         Write-Host "Camera reachable at $cameraIP"
     } else {
         Write-Host "Camera not reachable!"
     }
     ```
   * Save as:

     ```text
     C:\HomeGuard\camera_connect.ps1
     ```
2. Run the script:

   ```powershell
   cd C:\HomeGuard
   .\camera_connect.ps1
   ```

✅ Expected: Output: `Camera reachable at 192.168.20.2`.

📸 Screenshot: PowerShell window showing script output.

---

## Step 5 – Create Python Feed Handler (RTSP → HTTP)

1. On the HomeGuard server, create a new Python script:

   * Open **Notepad** or your editor of choice.
   * Save file as:

     ```text
     C:\HomeGuard\feed_server.py
     ```

2. Paste the following content (adjust RTSP URL if your camera uses a different path or credentials):

   ```python
   import cv2
   from flask import Flask, Response

   app = Flask(__name__)

   def gen_frames():
       # Adjust RTSP URL if needed (e.g., add username:password@)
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
   ```

3. In PowerShell, run the feed server:

   ```powershell
   cd C:\HomeGuard
   python .\feed_server.py
   ```

✅ Expected: Flask starts and listens on `0.0.0.0:8080` with log lines like `Running on http://0.0.0.0:8080/`.

📸 Screenshot: PowerShell showing Flask server startup.

---

## Step 6 – Verify Feed from Local Client

1. From the HomeGuard server itself, open a web browser and go to:

   ```text
   http://127.0.0.1:8080/video_feed
   ```
2. From a trusted MGMT or LAN client (depending on your firewall rules), browse to:

   ```text
   http://192.168.30.10:8080/video_feed
   ```
3. Confirm you see a live video feed in the browser.

✅ Expected: MJPEG stream of the doorbell camera appears and updates in real time.

📸 Screenshot: Browser showing the `/video_feed` stream.

---

## Step 7 – Open Firewall Path (LAN/MGMT → Feed Server)

> This step assumes you already have OpenWRT firewall zones defined. If not, you will later insert router configuration here.

1. SSH into the OpenWRT router from a management machine:

   ```bash
   ssh root@192.168.30.1
   ```
2. Add a firewall rule to allow LAN to access the feed server port on the MGMT zone:

   ```bash
   uci add firewall rule
   uci set firewall.@rule[-1].name='allow_lan_to_mgmt_8080'
   uci set firewall.@rule[-1].src='lan'
   uci set firewall.@rule[-1].dest='mgmt'
   uci set firewall.@rule[-1].dest_port='8080'
   uci set firewall.@rule[-1].proto='tcp'
   uci set firewall.@rule[-1].target='ACCEPT'
   uci commit firewall
   /etc/init.d/firewall restart
   ```

✅ Expected: Devices on the LAN zone can reach `http://192.168.30.10:8080/video_feed`.

📸 Screenshot:

* OpenWRT LuCI → Network → Firewall → Rules showing `allow_lan_to_mgmt_8080`,
* LAN browser accessing the video feed.

---

## Step 8 – Part 3 Verification Checklist

* [ ] `Test-Connection 192.168.20.2` succeeds from HomeGuard server.
* [ ] Camera web UI reachable at `http://192.168.20.2`.
* [ ] `camera_connect.ps1` outputs “Camera reachable…”.
* [ ] `feed_server.py` runs without error and serves `/video_feed`.
* [ ] Browser from server and LAN/MGMT client shows live feed.
* [ ] OpenWRT firewall rule exists to allow LAN → MGMT on TCP 8080.

📸 Required screenshots:

* Camera network configuration (static IP).
* `Test-Connection` output.
* Camera web UI.
* Flask feed in browser (local + remote).
* Firewall rule in OpenWRT.

---

# Part 4 – Local Processing & Event Storage

> Goal: Continuously monitor the camera stream, detect motion, save frames on motion, schedule this to run at startup, and manage stored footage.

---

## Step 1 – Create Motion Detection Script

1. On the HomeGuard server, create:

   ```text
   C:\HomeGuard\motion_detect.py
   ```

2. Paste the following:

   ```python
   import cv2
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
       if count > 5000:
           timestamp = datetime.datetime.now().strftime("%Y%m%d_%H%M%S")
           filename = os.path.join(output_dir, f"motion_{timestamp}.jpg")
           cv2.imwrite(filename, frame)
   ```

3. Test run manually:

   ```powershell
   cd C:\HomeGuard
   python .\motion_detect.py
   ```

4. Move in front of the camera to generate motion for ~10–20 seconds, then stop the script (Ctrl + C).

5. Check saved images:

   ```powershell
   Get-ChildItem "C:\HomeGuard\footage"
   ```

✅ Expected: `motion_YYYYMMDD_HHMMSS.jpg` files appear in `C:\HomeGuard\footage`.

📸 Screenshot: File Explorer showing motion snapshots.

---

## Step 2 – Schedule Motion Detection at Startup (Task Scheduler)

1. Open **Task Scheduler**:

   * Start Menu → type `Task Scheduler` → open.
2. In the right panel, click **Create Task…**.
3. On the **General** tab:

   * Name: `HomeGuardMotion`
   * Select **Run whether user is logged on or not**
   * Check **Run with highest privileges**
4. On the **Triggers** tab:

   * Click **New…**
   * Begin the task: **At startup**
   * Click **OK**
5. On the **Actions** tab:

   * Click **New…**
   * Action: **Start a program**
   * Program/script:

     ```text
     python.exe
     ```
   * Add arguments:

     ```text
     C:\HomeGuard\motion_detect.py
     ```
   * Start in (optional):

     ```text
     C:\HomeGuard
     ```
   * Click **OK**
6. Click **OK** to create the task.
7. When prompted, enter admin credentials.

*(CLI equivalent for reference / automation):*

```powershell
$Action = New-ScheduledTaskAction -Execute "python.exe" -Argument "C:\HomeGuard\motion_detect.py"
$Trigger = New-ScheduledTaskTrigger -AtStartup
Register-ScheduledTask -Action $Action -Trigger $Trigger -TaskName "HomeGuardMotion" -Description "Start HomeGuard+ motion detector on boot"
```

8. Test: **Right-click** the `HomeGuardMotion` task → **Run**.

✅ Expected: Task runs, and new `motion_*.jpg` images appear when there is movement.

📸 Screenshot: Task Scheduler showing `HomeGuardMotion` with Trigger “At startup” and Action “Start a program (python.exe…)”.

---

## Step 3 – Configure Logging for Events

1. On the HomeGuard server, decide log file path:

   ```powershell
   $logPath = "C:\HomeGuard\logs\events.log"
   ```

2. Add a simple logging function to a PowerShell script (for use by other automation or manual checks). For example, create:

   ```text
   C:\HomeGuard\log_event.ps1
   ```

   with:

   ```powershell
   param(
       [Parameter(Mandatory=$true)]
       [string]$Message
   )

   $logPath = "C:\HomeGuard\logs\events.log"
   $Time = Get-Date -Format "yyyy-MM-dd HH:mm:ss"
   Add-Content -Path $logPath -Value "$Time : $Message"
   ```

3. Test it:

   ```powershell
   cd C:\HomeGuard
   .\log_event.ps1 -Message "Motion detection initialized"
   Get-Content "C:\HomeGuard\logs\events.log" -Tail 5
   ```

✅ Expected: A line with timestamp and message appears in `events.log`.

📸 Screenshot: `events.log` contents with test entry.

---

## Step 4 – Data Retention Cleanup (30-Day Window)

1. Create a cleanup script:

   ```text
   C:\HomeGuard\cleanup_footage.ps1
   ```

2. Paste:

   ```powershell
   Get-ChildItem "C:\HomeGuard\footage" |
       Where-Object { $_.LastWriteTime -lt (Get-Date).AddDays(-30) } |
       Remove-Item -Force
   ```

3. Test it manually:

   ```powershell
   cd C:\HomeGuard
   .\cleanup_footage.ps1
   ```

4. (Optional) Schedule this cleanup to run daily:

   ```powershell
   $Action = New-ScheduledTaskAction -Execute "powershell.exe" -Argument "-File C:\HomeGuard\cleanup_footage.ps1"
   $Trigger = New-ScheduledTaskTrigger -Daily -At "02:30"
   Register-ScheduledTask -Action $Action -Trigger $Trigger -TaskName "HomeGuardCleanup"
   ```

✅ Expected: Files older than 30 days are removed automatically on schedule.

📸 Screenshot: Task Scheduler showing `HomeGuardCleanup` task.

---

## Step 5 – Remote Feed Access Test Over Tailscale

1. From an **external device** that is part of the same Tailscale tailnet:

   * Open a browser.
   * Browse to:

     ```text
     http://<homeguard-tailscale-ip>:8080/video_feed
     ```

     or, if using MagicDNS:

     ```text
     http://homeguard-server.tailnet-name.ts.net:8080/video_feed
     ```
2. Confirm the live feed loads and appears responsive.

✅ Expected: Encrypted tunnel via Tailscale provides a remote view of the camera feed.

📸 Screenshot: Remote device browser showing the HomeGuard feed over Tailscale.

---

## Step 6 – Part 4 Verification Checklist

* [ ] `motion_detect.py` runs and creates `motion_*.jpg` files when movement occurs.
* [ ] `HomeGuardMotion` task exists and runs at startup.
* [ ] `events.log` file exists and can be appended to via `log_event.ps1`.
* [ ] `cleanup_footage.ps1` exists and (optionally) `HomeGuardCleanup` is scheduled.
* [ ] Remote device via Tailscale can reach `http://...:8080/video_feed`.

📸 Required screenshots:

* `C:\HomeGuard\footage` with motion snapshots.
* Task Scheduler showing `HomeGuardMotion` (and `HomeGuardCleanup` if used).
* `events.log` sample.
* Remote Tailscale feed access.

---

````markdown
# Part 5 – AI Detection & Notification System

> Goal: Add AI-based face/motion detection on the server and send alerts to a local webhook (and optionally Discord/email).

---

## Step 1 – Install Additional Python Dependencies

> If you already installed `flask`, `opencv-python`, and `numpy` in Part 1, you only need the extra packages here.

1. Open **PowerShell** on the HomeGuard server.
2. Run:
   ```powershell
   pip install opencv-python numpy imutils flask requests
````

✅ Expected: All packages install successfully without error.

📸 Screenshot: PowerShell output of the `pip install` command.

---

## Step 2 – Create the AI Detection Script

1. Create a new file:

   ```text
   C:\HomeGuard\ai_detect.py
   ```

2. Paste the following:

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

3. Save the file.

---

## Step 3 – Create the Local Alert Webhook Server

1. Create a new file:

   ```text
   C:\HomeGuard\alert_server.py
   ```

2. Paste:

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

3. Save the file.

---

## Step 4 – Test AI Detection + Alert Flow Locally

1. In **PowerShell**, start the alert server:

   ```powershell
   cd C:\HomeGuard
   python .\alert_server.py
   ```

2. Open another **PowerShell** window on the same server.

3. Start the AI detection script:

   ```powershell
   cd C:\HomeGuard
   python .\ai_detect.py
   ```

4. Move your face or body in front of the camera for several seconds.

5. Stop both scripts with `Ctrl + C`.

6. Check the footage directory:

   ```powershell
   Get-ChildItem "C:\HomeGuard\footage" | Where-Object { $_.Name -like "detected_*.jpg" }
   ```

7. Check the alerts log:

   ```powershell
   Get-Content "C:\HomeGuard\logs\alerts.log" -Tail 10
   ```

✅ Expected:

* `detected_*.jpg` images are created.
* `alerts.log` contains entries like `YYYY-MM-DD HH:MM:SS - Face Detected - C:\HomeGuard\footage\detected_*.jpg`.
* `alert_server.py` console shows `ALERT RECEIVED: ...`.

📸 Screenshots:

* PowerShell running `alert_server.py` with “ALERT RECEIVED” lines.
* `C:\HomeGuard\footage` showing `detected_*.jpg` files.
* `alerts.log` content.

---

## Step 5 – Optional Notification Extension (Discord Webhook)

1. Obtain a Discord webhook URL from your Discord server (Server Settings → Integrations → Webhooks).

2. Modify `ai_detect.py` to include this block inside the `if len(faces) > 0:` section, after `requests.post(webhook_url, ...)`:

   ```python
           # Optional: Discord notification
           discord_webhook = "https://discord.com/api/webhooks/<webhook_id>/<token>"
           try:
               requests.post(
                   discord_webhook,
                   json={"content": f"🚨 Face Detected at {timestamp}! See {filename}"}
               )
           except Exception as e:
               print(f"Failed to send Discord alert: {e}")
   ```

3. Replace `<webhook_id>/<token>` with your actual Discord webhook details.

4. Restart `ai_detect.py` and test again.

✅ Expected: In addition to local `alerts.log`, you receive a Discord message in the configured channel.

📸 Screenshot: Discord channel showing the alert.

---

## Step 6 – Router Firewall Rule for Webhook Port (If Needed)

> Only needed if another host (not the AI script’s host) sends alerts into `alert_server.py` on TCP/5000 across firewall zones.

1. SSH into the OpenWRT router:

   ```bash
   ssh root@192.168.30.1
   ```
2. Add firewall rule (example: MGMT → MGMT or a different zone to MGMT port 5000):

   ```bash
   uci add firewall rule
   uci set firewall.@rule[-1].name='allow_mgmt_5000'
   uci set firewall.@rule[-1].src='mgmt'
   uci set firewall.@rule[-1].dest_port='5000'
   uci set firewall.@rule[-1].proto='tcp'
   uci set firewall.@rule[-1].target='ACCEPT'
   uci commit firewall
   /etc/init.d/firewall restart
   ```

✅ Expected: Hosts in the specified zone can reach `http://192.168.30.10:5000/alert`.

📸 Screenshot: LuCI Firewall rules showing `allow_mgmt_5000`.

---

## Step 7 – Part 5 Verification Checklist

* [ ] `ai_detect.py` captures `detected_*.jpg` files when faces are present.
* [ ] `alert_server.py` logs entries into `C:\HomeGuard\logs\alerts.log`.
* [ ] Optional Discord integration sends alerts to configured channel.
* [ ] Firewall rules allow required intra-zone access to port 5000 (if applicable).

📸 Required screenshots:

* `alerts.log` entries.
* AI detection images.
* (If used) Discord notification.

---

# Part 6 – Web Dashboard Interface

> Goal: Provide a browser-accessible dashboard showing the live feed and recent alerts, running on the HomeGuard server.

---

## Step 1 – Confirm Required Packages

> You should already have `flask` and `jinja2` if you followed earlier steps, but verify here.

1. In **PowerShell**:

   ```powershell
   pip install flask flask_socketio jinja2
   ```

✅ Expected: Packages install successfully; if already installed, `Requirement already satisfied` appears.

---

## Step 2 – Create Web Directory Structure

1. Create the folder structure:

   ```powershell
   New-Item -ItemType Directory -Force -Path "C:\HomeGuard\web"
   New-Item -ItemType Directory -Force -Path "C:\HomeGuard\web\templates"
   New-Item -ItemType Directory -Force -Path "C:\HomeGuard\web\static"
   ```
2. Verify:

   ```powershell
   Get-ChildItem "C:\HomeGuard\web" -Recurse
   ```

📸 Screenshot: File Explorer showing `C:\HomeGuard\web\templates` and `static`.

---

## Step 3 – Create Dashboard HTML Template

1. Create:

   ```text
   C:\HomeGuard\web\templates\index.html
   ```

2. Paste:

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

3. Save the file.

---

## Step 4 – Create Dashboard Stylesheet

1. Create:

   ```text
   C:\HomeGuard\web\static\styles.css
   ```

2. Paste:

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

3. Save the file.

---

## Step 5 – Create Flask Dashboard Backend

1. Create:

   ```text
   C:\HomeGuard\web\app.py
   ```

2. Paste:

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
       alerts_file = r"C:\HomeGuard\logs\alerts.log"
       alerts = []
       if os.path.exists(alerts_file):
           with open(alerts_file, "r") as f:
               alerts = f.readlines()[-10:]
       return render_template('index.html', alerts=alerts)

   @app.route('/video_feed')
   def video_feed():
       return Response(gen_frames(), mimetype='multipart/x-mixed-replace; boundary=frame')

   if __name__ == "__main__":
       app.run(host="0.0.0.0", port=8080)
   ```

3. Save the file.

---

## Step 6 – Test Dashboard Manually

1. In **PowerShell**:

   ```powershell
   cd C:\HomeGuard\web
   python .\app.py
   ```
2. On the HomeGuard server, open a browser and go to:

   ```text
   http://127.0.0.1:8080/
   ```
3. From a LAN/MGMT client:

   ```text
   http://192.168.30.10:8080/
   ```

✅ Expected:

* The page shows a live feed image.
* The “Recent Alerts” list displays entries from `alerts.log` (if present).

📸 Screenshot: Dashboard page showing the feed + alerts.

---

## Step 7 – Run Dashboard as a Windows Service (NSSM)

> Assumes `nssm.exe` is already downloaded and placed in a directory in PATH or e.g. `C:\Tools\nssm\nssm.exe`.

1. In **PowerShell**:

   ```powershell
   nssm install HomeGuardWeb "python.exe" "C:\HomeGuard\web\app.py"
   ```
2. Open **Services.msc**:

   * Confirm a service named **HomeGuardWeb** exists.
3. Start the service:

   ```powershell
   nssm start HomeGuardWeb
   ```
4. Re-test dashboard access from a browser:

   ```text
   http://192.168.30.10:8080/
   ```

✅ Expected:

* Service starts automatically on boot.
* Dashboard is available without manually running `app.py`.

📸 Screenshots:

* NSSM GUI config (if used).
* Services console showing `HomeGuardWeb` running.

---

## Step 8 – Part 6 Verification Checklist

* [ ] `C:\HomeGuard\web\templates\index.html` exists.
* [ ] `C:\HomeGuard\web\static\styles.css` exists.
* [ ] `app.py` runs and serves the dashboard.
* [ ] Dashboard reachable on `http://192.168.30.10:8080/`.
* [ ] `HomeGuardWeb` NSSM service installed and running.

📸 Required screenshots:

* Dashboard UI.
* Services console or NSSM config.

---

# Part 7 – System Backup & Monitoring

> Goal: Implement automatic backups of the HomeGuard directory, basic system monitoring, and integrity checks.

---

## Step 1 – Create Backup Script

1. Create:

   ```text
   C:\HomeGuard\backup.ps1
   ```

2. Paste:

   ```powershell
   $source = "C:\HomeGuard"
   $destination = "D:\Backups\HomeGuard_{0}" -f (Get-Date -Format yyyyMMdd)
   Copy-Item $source -Destination $destination -Recurse -Force
   Write-Host "Backup completed: $destination"
   ```

3. Test manually:

   ```powershell
   cd C:\HomeGuard
   .\backup.ps1
   ```

✅ Expected: A directory such as `D:\Backups\HomeGuard_20251116` is created with a copy of `C:\HomeGuard`.

📸 Screenshot: `D:\Backups` showing a `HomeGuard_YYYYMMDD` folder.

---

## Step 2 – Schedule Daily Backup Task

1. In **Task Scheduler**:

   * Create a task named `HomeGuardBackup`.

2. Or, via PowerShell:

   ```powershell
   $Action = New-ScheduledTaskAction -Execute "powershell.exe" -Argument "-File C:\HomeGuard\backup.ps1"
   $Trigger = New-ScheduledTaskTrigger -Daily -At "03:00AM"
   Register-ScheduledTask -Action $Action -Trigger $Trigger -TaskName "HomeGuardBackup"
   ```

3. Verify in Task Scheduler that the task is present and set to run at 03:00.

✅ Expected: Task runs nightly and creates new dated backup folders.

📸 Screenshot: Task Scheduler entry for `HomeGuardBackup`.

---

## Step 3 – Install Glances for Live Resource Monitoring (Optional)

1. In **PowerShell**:

   ```powershell
   pip install glances
   glances
   ```

2. Observe CPU, memory, and process usage as the system runs.

✅ Expected: Glances interface displays live resource metrics.

📸 Screenshot: Glances output (optional).

---

## Step 4 – Generate Periodic System Usage Reports

1. Create:

   ```text
   C:\HomeGuard\system_usage.ps1
   ```

2. Paste:

   ```powershell
   Get-Process |
     Sort-Object CPU -Descending |
     Select-Object -First 10 |
     Out-File "C:\HomeGuard\logs\system_usage.txt"
   ```

3. Test:

   ```powershell
   cd C:\HomeGuard
   .\system_usage.ps1
   ```

✅ Expected: `system_usage.txt` contains a top-10 process list by CPU.

📸 Screenshot: `system_usage.txt` open in Notepad.

---

## Step 5 – Integrity Check for Critical Files

1. Compute and store hashes for key scripts:

   ```powershell
   Get-FileHash "C:\HomeGuard\motion_detect.py" ,
                "C:\HomeGuard\ai_detect.py" ,
                "C:\HomeGuard\web\app.py" |
       Out-File "C:\HomeGuard\logs\hashes.txt"
   ```

2. To verify later, rerun the `Get-FileHash` command and compare with `hashes.txt`.

✅ Expected: `hashes.txt` stores SHA256 hashes for quick tamper detection.

📸 Screenshot: `hashes.txt` content.

---

## Step 6 – Optional Remote Log Sync

1. If you have a central log server or NAS share (e.g. `\\192.168.30.15\HomeGuardLogs`), run:

   ```powershell
   robocopy "C:\HomeGuard\logs" "\\192.168.30.15\HomeGuardLogs" /MIR
   ```

2. You may also schedule this via Task Scheduler similar to the backup script.

✅ Expected: Logs are mirrored to the remote share.

📸 Screenshot: Remote share showing synced logs.

---

## Step 7 – Part 7 Verification Checklist

* [ ] `backup.ps1` exists and creates dated backup folders.
* [ ] `HomeGuardBackup` task scheduled at chosen time.
* [ ] `system_usage.txt` is generated by `system_usage.ps1`.
* [ ] `hashes.txt` contains hashes for key scripts.
* [ ] Optional remote log sync works (if configured).

📸 Required screenshots:

* Backup directory.
* Task Scheduler for `HomeGuardBackup`.
* `hashes.txt`.

---

# Part 8 – Testing & Validation

> Goal: Validate overall system functionality—network, feeds, AI detection, dashboard, security posture, and performance.

---

## Step 1 – Network Connectivity Checks

1. From the HomeGuard server or a diagnostic host, run:

   ```bash
   ping 192.168.10.1        # LAN gateway
   ping 192.168.20.1        # CAMERA gateway
   ping 192.168.30.10       # HomeGuard server
   ```

2. Verify Tailscale status on the server:

   ```powershell
   tailscale status
   ```

✅ Expected: All pings succeed, `tailscale status` shows connected peers.

📸 Screenshot: Ping outputs and `tailscale status`.

---

## Step 2 – Camera Feed Test

1. From a machine in LAN/MGMT:

   ```bash
   curl http://192.168.30.10:8080/video_feed --output test_stream.jpg
   ```
2. Open `test_stream.jpg` and confirm it contains a frame from the camera.

✅ Expected: File exists and looks like a camera snapshot.

📸 Screenshot: `test_stream.jpg` viewed in an image viewer.

---

## Step 3 – AI Event Detection Test

1. Ensure:

   * `alert_server.py` (or its service equivalent) is running.
   * `ai_detect.py` is running (or scheduled).
2. Walk in front of the doorbell camera for 10–20 seconds.
3. Check:

   ```powershell
   Get-ChildItem "C:\HomeGuard\footage" | Where-Object { $_.Name -like "detected_*.jpg" }
   Get-Content "C:\HomeGuard\logs\alerts.log" -Tail 10
   ```

✅ Expected:

* New `detected_*.jpg` files.
* New alert entries.

📸 Screenshot: New detection images and log entries.

---

## Step 4 – Web Dashboard Validation

1. From a LAN or Tailscale-connected device:

   ```text
   http://192.168.30.10:8080/
   ```

   or

   ```text
   http://homeguard-server.tailnet-name.ts.net:8080/
   ```
2. Confirm:

   * Live feed is visible.
   * Recent alerts list populates with recent events.
   * Page responds reasonably fast.

📸 Screenshot: Dashboard displaying live feed and alerts.

---

## Step 5 – Security Verification with Nmap

1. From a trusted internal host:

   ```bash
   nmap -sS 192.168.30.10
   ```
2. Review the output.

✅ Expected:

* Only required ports are open (e.g., 8080 for dashboard/feed, 5000 if webhook exposed).
* No unexpected open ports.

📸 Screenshot: Nmap output.

---

## Step 6 – Log Review

1. Review alerts:

   ```powershell
   Get-Content "C:\HomeGuard\logs\alerts.log" -Tail 20
   ```
2. Review motion/events:

   ```powershell
   Get-Content "C:\HomeGuard\logs\events.log" -Tail 20
   ```
3. Review system usage (if configured):

   ```powershell
   Get-Content "C:\HomeGuard\logs\system_usage.txt"
   ```

✅ Expected: Logs show regular activity, no obvious errors or stack traces.

📸 Screenshot: Portions of key logs.

---

## Step 7 – Performance Benchmark

1. On the HomeGuard server, while streaming and detecting, run:

   ```powershell
   Get-Counter '\Processor(_Total)\% Processor Time'
   Get-Counter '\Memory\Available MBytes'
   ```

2. Observe CPU usage and available memory; ensure the system remains within acceptable limits for your hardware.

📸 Screenshot: Counter outputs.

---

## Step 8 – Backup Snapshot / System Image

1. Create a full backup snapshot using Windows Backup (if desired):

   ```powershell
   wbadmin start backup -backupTarget:D: -include:C: -quiet
   ```

2. Verify the backup reports success.

📸 Screenshot: wbadmin job completion or backup status.

---

## Step 9 – Part 8 Verification Checklist

* [ ] Network connectivity to all subnets confirmed.
* [ ] Camera feed retrievable via `/video_feed`.
* [ ] AI detection and alerts working.
* [ ] Dashboard accessible via LAN and optionally Tailscale.
* [ ] Nmap scan shows only expected ports open.
* [ ] Logs and performance counters look healthy.
* [ ] Full system backup completed.

---

# Part 9 – Documentation & User Configuration

> Goal: Finalize operator-facing documentation, confirm directory structure, and provide configuration export and retirement procedures.

---

## Step 1 – Confirm Final Directory Layout

1. On the HomeGuard server, run:

   ```powershell
   tree C:\HomeGuard /F
   ```

   (If `tree` is unavailable in PowerShell, run it in `cmd`.)

2. Verified layout should resemble:

   ```text
   C:\HomeGuard\
   │
   ├── footage\
   ├── logs\
   │   ├── alerts.log
   │   ├── events.log
   │   ├── hashes.txt
   │   └── system_usage.txt
   │
   ├── web\
   │   ├── templates\
   │   │   └── index.html
   │   ├── static\
   │   │   └── styles.css
   │   └── app.py
   │
   ├── ai_detect.py
   ├── motion_detect.py
   ├── feed_server.py
   ├── alert_server.py
   ├── camera_connect.ps1
   ├── backup.ps1
   ├── cleanup_footage.ps1
   ├── log_event.ps1
   ├── system_usage.ps1
   └── config\   (optional)
   ```

📸 Screenshot: Directory tree or File Explorer view.

---

## Step 2 – Create Setup Documentation File

1. Create:

   ```text
   C:\HomeGuard\docs
   C:\HomeGuard\docs\setup.md
   ```

2. Paste:

   ```markdown
   # HomeGuard+ Setup Documentation

   ## Network Zones
   | Zone   | Purpose         | Subnet           |
   |--------|-----------------|------------------|
   | LAN    | Trusted clients | 192.168.10.0/24  |
   | CAMERA | IoT devices     | 192.168.20.0/24  |
   | MGMT   | Admin/storage   | 192.168.30.0/24  |

   ## Required Software
   - OpenWRT Router (stable)
   - Windows 10/11 Pro
   - Python 3.11
   - Tailscale
   - Flask, OpenCV, Requests, etc.
   ```

3. Adjust table and software list as needed for the final build.

---

## Step 3 – Maintenance Documentation

1. Create:

   ```text
   C:\HomeGuard\docs\maintenance.md
   ```
2. Paste:

   ```markdown
   # Maintenance Tasks

   ## Weekly
   - Review `alerts.log` and `events.log`.
   - Verify camera connectivity.
   - Confirm backup and scheduled tasks ran.

   ## Monthly
   - Validate hashes in `hashes.txt`.
   - Confirm `cleanup_footage.ps1` is running and old files are removed.
   - Check disk usage on C: and backup drive.

   ## Emergency
   - Use restore point "Pre-HomeGuard Setup" if major config breaks.
   - Verify Tailscale connectivity before remote troubleshooting.
   ```

---

## Step 4 – Export Configuration (Router & Tasks)

> Router export only if you have ssh/uci access configured.

1. From the OpenWRT router:

   ```bash
   uci export > /etc/config/homeguard_backup
   ```

2. Copy to server (from server or another host):

   ```powershell
   scp root@192.168.1.1:/etc/config/homeguard_backup C:\HomeGuard\config\
   ```

3. Export Windows scheduled tasks:

   ```powershell
   Export-ScheduledTask -TaskName "HomeGuardMotion" | Out-File "C:\HomeGuard\config\HomeGuardMotion.xml"
   Export-ScheduledTask -TaskName "HomeGuardBackup" | Out-File "C:\HomeGuard\config\HomeGuardBackup.xml"
   Export-ScheduledTask -TaskName "HomeGuardCleanup" | Out-File "C:\HomeGuard\config\HomeGuardCleanup.xml"
   ```

📸 Screenshot: `C:\HomeGuard\config` contents.

---

## Step 5 – Operator Command Summary

Document key commands (e.g. in `C:\HomeGuard\docs\operator_commands.md`):

```markdown
Function | Command | Notes
-------- | ------- | -----
Check AI detection status | `python C:\HomeGuard\ai_detect.py` | Manual run
Start dashboard manually | `python C:\HomeGuard\web\app.py` | Should normally run as service
Backup system | `C:\HomeGuard\backup.ps1` | Manual backup
Verify alerts | `Get-Content C:\HomeGuard\logs\alerts.log -Tail 10` | Shows latest detections
Test camera reachability | `.\camera_connect.ps1` | Basic connectivity
Restart web service | `nssm restart HomeGuardWeb` | Requires NSSM
```

---

## Step 6 – Retirement and Data Sanitization Procedure

> Only perform if you intend to decommission the system.

1. Wipe free space and HomeGuard data:

   ```powershell
   cipher /w:C:\
   Remove-Item C:\HomeGuard -Recurse -Force
   ```
2. Revoke Tailscale keys:

   * Use Tailscale admin console to remove the node.
3. Factory reset router and wipe config:

   * Use OpenWRT **System → Backup / Flash Firmware → Reset to defaults**, or
   * Hardware reset button per device manual.

📸 Screenshot: Tailscale admin panel showing node removed (optional).

---

## Step 7 – Part 9 Verification Checklist

* [ ] Directory layout matches final spec.
* [ ] `docs\setup.md`, `docs\maintenance.md`, and `docs\operator_commands.md` exist and are filled out.
* [ ] Router and scheduled tasks config exported to `C:\HomeGuard\config`.
* [ ] Retirement procedure documented and understood.

---

# Part 10 – Version Control & Future Expansion

> Goal: Put the HomeGuard+ configuration and code under version control, and prepare for future expansion (CI/CD, multi-node, security hardening).  
> **Note:** This part is optional but recommended for maintainability.

---

## Step 1 – Initialize Git Repository on HomeGuard Server

1. Install Git if not already installed. On Windows, either:
   - Download from `https://git-scm.com/download/win` and run installer  
   **or**
   - Use winget:
     ```powershell
     winget install --id Git.Git -e
     ```

2. Open **PowerShell** and initialize Git inside `C:\HomeGuard`:
   ```powershell
   cd C:\HomeGuard
   git init


3. Configure basic Git identity (if not already set):

   ```powershell
   git config user.name "HomeGuard Admin"
   git config user.email "admin@example.local"
   ```

4. Add all files:

   ```powershell
   git add .
   ```

5. Commit the current working configuration:

   ```powershell
   git commit -m "Initial stable HomeGuard+ configuration"
   ```

✅ Expected: `.git` directory created and initial commit recorded.

📸 Screenshot: `git status` output showing “nothing to commit, working tree clean”.

---

## Step 2 – Optional Remote Repository (GitHub or Self-Hosted)

> If you want to store your config remotely (ensure no secrets are committed!).

1. Create a new **private** repository on your Git platform (e.g., GitHub) named `HomeGuard-Config`.

2. Add the remote URL (example uses GitHub):

   ```powershell
   cd C:\HomeGuard
   git remote add origin https://github.com/<username>/HomeGuard-Config.git
   ```

3. Push the local repo to remote:

   ```powershell
   git branch -M main
   git push -u origin main
   ```

✅ Expected: Repository available remotely with your config files.

📸 Screenshot: Remote repo page showing `HomeGuard` tree.

---

## Step 3 – Basic Update Workflow

> Use this whenever you change a script or configuration.

1. After editing scripts/config:

   ```powershell
   cd C:\HomeGuard
   git status
   ```
2. Review changed files.
3. Stage changes:

   ```powershell
   git add <file1> <file2>
   # or all:
   git add .
   ```
4. Commit:

   ```powershell
   git commit -m "Describe specific change (e.g. adjust motion threshold)"
   ```
5. Push (if using a remote):

   ```powershell
   git push
   ```

✅ Expected: Changes tracked with history and messages.

---

## Step 4 – Optional CI/CD Deployment (Windows + File Copy)

> This is a pattern if you want to pull changes from a remote repo to the HomeGuard server.
> (Only implement if your project requires automatic deployment from a central repo.)

1. On the HomeGuard server, ensure Git remote is set (from Step 2).

2. Create an update script:

   ```text
   C:\HomeGuard\update_from_git.ps1
   ```

3. Paste:

   ```powershell
   cd C:\HomeGuard
   git fetch origin
   git pull origin main
   ```

4. Test:

   ```powershell
   cd C:\HomeGuard
   .\update_from_git.ps1
   ```

✅ Expected: Local repo syncs to latest version from `main`.

📸 Screenshot: `git pull` output showing “Already up to date” or listing updated files.

---

## Step 5 – Future Expansion: Multi-Camera Support (Planning Hooks Only)

> This section just creates placeholders/hooks; actual multi-camera logic can be filled later.

1. Create directories for additional cameras:

   ```powershell
   New-Item -ItemType Directory -Force -Path "C:\HomeGuard\footage\cam1"
   New-Item -ItemType Directory -Force -Path "C:\HomeGuard\footage\cam2"
   ```

2. Add placeholder config file:

   ```text
   C:\HomeGuard\config\cameras.json
   ```

3. Example placeholder JSON:

   ```json
   {
     "cameras": [
       {
         "name": "front_door",
         "rtsp_url": "rtsp://192.168.20.2:554/stream",
         "output_dir": "C:\\HomeGuard\\footage\\cam1"
       },
       {
         "name": "driveway",
         "rtsp_url": "rtsp://192.168.20.3:554/stream",
         "output_dir": "C:\\HomeGuard\\footage\\cam2"
       }
     ]
   }
   ```

4. Commit this structure:

   ```powershell
   cd C:\HomeGuard
   git add config\cameras.json
   git commit -m "Add multi-camera configuration placeholder"
   ```

✅ Expected: Config in place for future multi-camera code to consume.

---

## Step 6 – Future Expansion: Security Hardening Hooks

> Add locations for future security rules or scripts (no behavior change yet).

1. Create a dedicated security config directory:

   ```powershell
   New-Item -ItemType Directory -Force -Path "C:\HomeGuard\security"
   ```

2. Create placeholder files:

   ```text
   C:\HomeGuard\security\firewall_rules_notes.md
   C:\HomeGuard\security\hardening_checklist.md
   ```

3. Example content for `hardening_checklist.md`:

   ```markdown
   # Hardening Checklist (Future)

   - [ ] Enforce HTTPS on dashboard (reverse proxy or Flask SSL).
   - [ ] Add authentication to dashboard (basic auth or JWT).
   - [ ] Limit Tailscale ACLs to specific user accounts.
   - [ ] Implement Sysmon + central log collection.
   - [ ] Periodic vulnerability scans on HomeGuard server.
   ```

4. Commit:

   ```powershell
   cd C:\HomeGuard
   git add security\*.*
   git commit -m "Add security hardening placeholders"
   ```

---

## Step 7 – Future Expansion: SIEM / Log Shipping Hook

> Prepare for integration with Wazuh, Splunk, or other SIEM in the future.

1. Create:

   ```text
   C:\HomeGuard\config\log_shipping.md
   ```

2. Example content:

   ```markdown
   # Log Shipping Plan (Future)

   Sources:
   - C:\HomeGuard\logs\alerts.log
   - C:\HomeGuard\logs\events.log
   - C:\HomeGuard\logs\system_usage.txt

   Target:
   - SIEM/Log server: <TBD>

   Agent:
   - Wazuh Agent / Winlogbeat / Custom script (TBD)
   ```

3. Commit:

   ```powershell
   cd C:\HomeGuard
   git add config\log_shipping.md
   git commit -m "Add SIEM/log shipping plan document"
   ```

---

## Step 8 – Part 10 Verification Checklist

* [ ] Git repository initialized in `C:\HomeGuard`.
* [ ] At least one commit with baseline configuration.
* [ ] (Optional) Remote private repo configured and tested.
* [ ] `update_from_git.ps1` exists and can pull updates.
* [ ] `config\cameras.json` placeholder exists for multi-camera expansion.
* [ ] `security\` directory with hardening placeholders exists.
* [ ] `config\log_shipping.md` exists for future SIEM integration.

📸 Recommended screenshots:

* `git log --oneline` showing commit history.
* Remote repo view (if used).
* `C:\HomeGuard\config` and `C:\HomeGuard\security` folder views.

---

# Part 1 – Router & Network Build (OpenWRT)

> Goal: Configure an OpenWRT router with three isolated networks:  
> **LAN (192.168.10.0/24)**, **CAMERA (192.168.20.0/24)**, **MGMT (192.168.30.0/24)**,  
> and basic firewall rules to support the HomeGuard server + camera layout.

> Assumption: Your router is already running OpenWRT with LuCI (web UI) enabled.

---

## Step 1 – Factory Reset and Initial Login (If Needed)

1. If this router has old configs, perform a reset:
   - Press and hold the **RESET** button per vendor instructions  
     **or**  
   - In LuCI: **System → Backup / Flash Firmware → Perform reset**.
2. Connect a laptop/PC to any LAN port (e.g. LAN1).
3. Set the PC to obtain IP via DHCP.
4. Open a browser and go to:
   ```text
   http://192.168.1.1


5. Set a **root password** when prompted.

📸 Screenshot: LuCI login screen and password setup.

---

## Step 2 – Change Default LAN Network to 192.168.10.0/24

1. In LuCI, go to:
   **Network → Interfaces**.
2. Click **Edit** on the `LAN` interface.
3. Under the **General Settings** tab:

   * IPv4 address: `192.168.10.1`
   * IPv4 netmask: `255.255.255.0`
   * IPv4 gateway: *(leave empty for now or your WAN router if applicable)*
4. Click the **DHCP Server** tab → **General Setup**:

   * Ensure **“Ignore interface”** is **unchecked**.
   * Start: `100`
   * Limit: `150`
     (This gives pool `192.168.10.100 – 192.168.10.249`.)
   * Lease time: `12h` (or your preference).
5. Click **Save & Apply**.
6. Your PC will get a new IP like `192.168.10.100`. Reconnect if needed.
7. Log back into LuCI at:

   ```text
   http://192.168.10.1
   ```

📸 Screenshot: LAN interface page showing `192.168.10.1`.

---

## Step 3 – Identify Physical LAN Ports (lan1, lan2, lan3, etc.)

> This step maps physical ports to logical devices (lan1, lan2, lan3).

1. In LuCI, go to:
   **Network → Devices**.
2. Locate devices named like:

   * `lan1`, `lan2`, `lan3`, `wan` (names can vary slightly).
3. Decide your usage:

   * `lan1` → **LAN** (trusted clients / normal devices)
   * `lan2` → **CAMERA** (doorbell camera)
   * `lan3` → **MGMT** (HomeGuard server and admin devices)
4. Physically label/remember these port mappings.

📸 Screenshot: Devices page showing lan1/lan2/lan3.

---

## Step 4 – Create CAMERA Network (192.168.20.0/24) on lan2

1. In LuCI, go to:
   **Network → Interfaces → Add new interface…**
2. Interface name: `camera`
3. Protocol: `Static address`
4. Device: **lan2** (or the port you chose for CAMERA).
5. Click **Create interface**.
6. On the new interface page (**General Settings**):

   * IPv4 address: `192.168.20.1`
   * IPv4 netmask: `255.255.255.0`
   * IPv4 gateway: *(leave blank – no upstream)*
   * DNS server: *(leave blank or set to router if needed)*
7. Go to the **DHCP Server** tab:

   * Make sure **“Ignore interface”** is **unchecked**.
   * Start: `100`
   * Limit: `100`
     (CAMERA pool: `192.168.20.100 – 192.168.20.199`.)
8. Click **Save** (but don’t Apply yet).

📸 Screenshot: CAMERA interface configuration page.

---

## Step 5 – Create MGMT Network (192.168.30.0/24) on lan3

1. In LuCI: **Network → Interfaces → Add new interface…**
2. Interface name: `mgmt`
3. Protocol: `Static address`
4. Device: **lan3** (port dedicated to management / HomeGuard server).
5. Click **Create interface**.
6. Under **General Settings**:

   * IPv4 address: `192.168.30.1`
   * IPv4 netmask: `255.255.255.0`
   * IPv4 gateway: *(leave blank or set per your upstream design)*
   * DNS server: *(optional)*
7. Under **DHCP Server → General Setup**:

   * Ensure **“Ignore interface”** is **unchecked**.
   * Start: `100`
   * Limit: `100`
     (MGMT pool: `192.168.30.100 – 192.168.30.199`.)
8. Click **Save & Apply**.

📸 Screenshot: MGMT interface configuration page.

---

## Step 6 – Configure Firewall Zones

1. In LuCI, go to:
   **Network → Firewall → General Settings**.
2. Confirm there is a `lan` zone:

   * Covered networks: `lan`
   * Input: `accept`
   * Output: `accept`
   * Forward: `reject`
3. Add a **CAMERA** zone:

   * Click **Add** under Zones.
   * Name: `camera`
   * Covered networks: check `camera`
   * Input: `reject`
   * Output: `accept`
   * Forward: `reject`
   * Masquerading: **unchecked**
   * MSS clamping: **unchecked**
   * Click **Save**.
4. Add a **MGMT** zone:

   * Click **Add** under Zones.
   * Name: `mgmt`
   * Covered networks: check `mgmt`
   * Input: `accept`
   * Output: `accept`
   * Forward: `reject`
   * Masquerading: **unchecked**
   * MSS clamping: **unchecked**
   * Click **Save**.

📸 Screenshot: Firewall zones page showing `lan`, `camera`, `mgmt`.

---

## Step 7 – Configure Zone Forwardings

1. Still on **Network → Firewall → General Settings**.
2. Under **Zone → Forwardings**, set:

   * From **mgmt** → To **lan** (allow mgmt to reach LAN).
   * From **mgmt** → To **camera** (allow mgmt to reach cameras).
   * Optionally: From **lan** → To **mgmt** (allow LAN clients to reach HomeGuard server).
3. Ensure there is **no** forwarding **from camera → lan** or **camera → mgmt**.
4. Click **Save & Apply**.

📸 Screenshot: Zone forwarding diagram showing mgmt→lan, mgmt→camera.

---

## Step 8 – Optional: Block CAMERA From the Internet

> If this router has a WAN uplink, ensure CAMERA cannot reach the Internet.

1. On the same Firewall page, verify:

   * `camera` zone has **no** forwarding to `wan`.
2. If a default `lan → wan` forwarding exists, make sure `camera` is **not** part of the `lan` zone.
3. Click **Save & Apply** if changes were made.

---

## Step 9 – Add Explicit Rules for HomeGuard Services (Ports 8080 & 5000)

> These rules ensure clients in LAN/MGMT can reach the HomeGuard server’s dashboard and webhook on the MGMT network.

### 9.1 – Allow LAN → MGMT on 8080 (Web Dashboard / Feed)

1. Go to: **Network → Firewall → Traffic Rules**.
2. Click **Add**.
3. Set:

   * Name: `allow_lan_to_mgmt_8080`
   * Protocol: `TCP`
   * Source zone: `lan`
   * Destination zone: `mgmt`
   * Destination port: `8080`
4. Click **Save**.

### 9.2 – Allow MGMT → MGMT on 5000 (Webhook – if used across hosts)

> If `alert_server.py` and `ai_detect.py` run on the **same** HomeGuard server, you don’t actually need router rules for 5000. This rule is only if other mgmt hosts might send alerts.

1. Still under **Traffic Rules**, click **Add**.
2. Set:

   * Name: `allow_mgmt_5000`
   * Protocol: `TCP`
   * Source zone: `mgmt`
   * Destination zone: `mgmt`
   * Destination port: `5000`
3. Click **Save & Apply**.

📸 Screenshot: Traffic rules list showing `allow_lan_to_mgmt_8080` and (if used) `allow_mgmt_5000`.

---

## Step 10 – Basic Network Verification From Clients

### 10.1 – Verify LAN Network

1. Plug a test PC into **LAN port (lan1)**.
2. Ensure NIC is set to DHCP.
3. Check its IP:

   * Should be in `192.168.10.100–199` range with gateway `192.168.10.1`.
4. Ping router:

   ```bash
   ping 192.168.10.1
   ```

---

### 10.2 – Verify CAMERA Network

1. Plug the **camera** into **lan2** (CAMERA port).
2. Access the camera (either via its own UI or temporary PC on same port) and set its static IP:

   * IP: `192.168.20.2`
   * Subnet: `255.255.255.0`
   * Gateway: `192.168.20.1`
   * DNS: `192.168.20.1`
3. Later, from the HomeGuard server on MGMT, you will ping `192.168.20.2` (covered in the Camera Integration part).

---

### 10.3 – Verify MGMT Network

1. Plug the **HomeGuard server** into **lan3** (MGMT port).
2. Use the static IP config from the Windows part:

   * IP: `192.168.30.10`
   * Subnet: `255.255.255.0`
   * Gateway: `192.168.30.1`
   * DNS: `192.168.30.1`
3. From:

   * **MGMT server**:

     ```powershell
     Test-Connection 192.168.30.1 -Count 4
     ```
   * **LAN client**:

     ```bash
     ping 192.168.30.10
     ```

✅ Expected:

* LAN client ↔ Router (192.168.10.1) → works.
* MGMT server ↔ Router (192.168.30.1) → works.
* LAN client → HomeGuard server (192.168.30.10) on TCP 8080 (after server is built) → allowed.
* Camera resides in `192.168.20.0/24`, reachable only from MGMT (and optionally from LAN if later allowed, but not needed directly).

📸 Screenshots:

* IP configuration from a LAN client.
* IP configuration from the HomeGuard server on MGMT.
* LuCI firewall overview showing zones and forwards.

---

## Step 11 – Part 1 Verification Checklist

* [ ] LAN interface set to `192.168.10.1/24` with DHCP enabled.
* [ ] CAMERA interface `camera` set on `lan2` with `192.168.20.1/24` + DHCP.
* [ ] MGMT interface `mgmt` set on `lan3` with `192.168.30.1/24` + DHCP.
* [ ] Firewall zones: `lan`, `camera`, `mgmt` correctly configured.
* [ ] Forwardings: `mgmt → lan`, `mgmt → camera` present; **no** `camera → lan/mgmt`.
* [ ] Traffic rules for `allow_lan_to_mgmt_8080` (and optional `allow_mgmt_5000`) exist.
* [ ] LAN client, MGMT server, and camera all get/hold correct IPs and can ping as expected.

---


# Part 11 – YOLO Detection Upgrade (Advanced / Optional)

> Goal: Replace/augment basic Haar-based detection with a **YOLO-based object detector** trained on your own footage (e.g., detect `person`, `package`, or `unknown` at the door).

> Note: This assumes the **core HomeGuard system is already working** (Parts 1–10).

---

## Step 1 – Create a YOLO Environment on the HomeGuard Server

1. Open **PowerShell** as Administrator on the HomeGuard server.
2. (Optional but recommended) Create a virtual environment for YOLO:

   ```powershell
   cd C:\HomeGuard
   python -m venv yolo-env
   .\yolo-env\Scripts\Activate.ps1


3. Install **PyTorch** and **Ultralytics YOLO** (this will pull dependencies):

   ```powershell
   pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu121
   pip install ultralytics
   ```

4. Verify YOLO is available:

   ```powershell
   yolo --help
   ```

✅ Expected: YOLO CLI help text prints with available subcommands.

📸 Screenshot: PowerShell showing successful `yolo --help`.

---

## Step 2 – Prepare a Dataset From Existing Footage

> We will export still images from your existing `C:\HomeGuard\footage` and label them for training.

1. Create dataset directories:

   ```powershell
   New-Item -ItemType Directory -Force -Path "C:\HomeGuard\datasets\yolo"
   New-Item -ItemType Directory -Force -Path "C:\HomeGuard\datasets\yolo\images"
   New-Item -ItemType Directory -Force -Path "C:\HomeGuard\datasets\yolo\labels"
   ```

2. Copy a subset of meaningful images:

   * Choose **good variety**: daytime/nighttime, different distances, with/without people, packages, etc.

   Example (simple bulk copy of existing frames):

   ```powershell
   Copy-Item "C:\HomeGuard\footage\*.jpg" "C:\HomeGuard\datasets\yolo\images" -Force
   ```

3. Optionally prune:

   * Manually remove useless/empty frames from `C:\HomeGuard\datasets\yolo\images` using File Explorer.

📸 Screenshot: `C:\HomeGuard\datasets\yolo\images` with a diverse set of frames.

---

## Step 3 – Install a Labeling Tool (LabelImg)

> We’ll use **LabelImg** to create YOLO-format bounding boxes and labels.

1. With your YOLO venv still activated:

   ```powershell
   pip install labelImg
   ```

2. Launch LabelImg:

   ```powershell
   labelImg
   ```

3. In LabelImg:

   * Set **Open Dir** to:

     ```text
     C:\HomeGuard\datasets\yolo\images
     ```
   * Set **Save Dir** to:

     ```text
     C:\HomeGuard\datasets\yolo\labels
     ```
   * Set **YOLO** format (from the menu: `View → YOLO` or `PascalVOC/YOLO` selector, depending on version).

4. Define the class list (examples):

   * `person`
   * `package`
   * `vehicle` (if you care about driveway)
   * `unknown`

5. For each image:

   * Draw bounding boxes around objects of interest.
   * Assign the correct class label.
   * Save → This creates a `.txt` file in `labels` with YOLO-format annotations.

✅ Expected: For each `image.jpg`, there is a corresponding `image.txt` in `labels`.

📸 Screenshot: LabelImg window with boxes drawn and classes selected.

---

## Step 4 – Organize Dataset Into Train / Val Splits

1. Create `train` and `val` subdirectories:

   ```powershell
   New-Item -ItemType Directory -Force -Path "C:\HomeGuard\datasets\yolo\images\train"
   New-Item -ItemType Directory -Force -Path "C:\HomeGuard\datasets\yolo\images\val"
   New-Item -ItemType Directory -Force -Path "C:\HomeGuard\datasets\yolo\labels\train"
   New-Item -ItemType Directory -Force -Path "C:\HomeGuard\datasets\yolo\labels\val"
   ```

2. Decide roughly **80% train / 20% val**.

3. Move images and labels together. Example (manual selection is recommended):

   * Move some images to train:

     ```powershell
     Move-Item "C:\HomeGuard\datasets\yolo\images\img001.jpg" "C:\HomeGuard\datasets\yolo\images\train"
     ```

   * Move its label likewise:

     ```powershell
     Move-Item "C:\HomeGuard\datasets\yolo\labels\img001.txt" "C:\HomeGuard\datasets\yolo\labels\train"
     ```

   * Repeat for val subset:

     ```powershell
     Move-Item "C:\HomeGuard\datasets\yolo\images\img050.jpg" "C:\HomeGuard\datasets\yolo\images\val"
     Move-Item "C:\HomeGuard\datasets\yolo\labels\img050.txt" "C:\HomeGuard\datasets\yolo\labels\val"
     ```

> Ensure that **every image in train/val has a matching label file** and vice versa.

📸 Screenshot: Directory tree under `datasets\yolo` showing `images\train/val` and `labels\train/val`.

---

## Step 5 – Create YOLO Dataset Config File

1. Create a YAML config:

   ```text
   C:\HomeGuard\datasets\yolo\homeguard.yaml
   ```

2. Paste:

   ```yaml
   path: C:\HomeGuard\datasets\yolo

   train: images/train
   val: images/val

   names:
     0: person
     1: package
     2: vehicle
     3: unknown
   ```

3. Save the file.

✅ Expected: YOLO now knows where your images/labels live and which classes exist.

---

## Step 6 – Train a YOLO Model

> We’ll use **YOLOv8n** (nano) or **YOLOv8s** (small) depending on compute. Start with `yolov8n.pt` for speed.

1. Ensure venv is active:

   ```powershell
   cd C:\HomeGuard
   .\yolo-env\Scripts\Activate.ps1
   ```

2. Run YOLO training:

   ```powershell
   yolo detect train model=yolov8n.pt data="C:\HomeGuard\datasets\yolo\homeguard.yaml" epochs=50 imgsz=640 project="C:\HomeGuard\models" name="homeguard_yolov8n"
   ```

   * `epochs=50` is a starting point; adjust depending on dataset size and training time.
   * `project` and `name` control output directory.

3. Wait for training to complete. YOLO will create folders like:

   ```text
   C:\HomeGuard\models\homeguard_yolov8n\
     ├── weights\
     │   ├── last.pt
     │   └── best.pt
     └── ...
   ```

✅ Expected: `best.pt` exists with your trained weights.

📸 Screenshot: YOLO training summary and `models\homeguard_yolov8n\weights` contents.

---

## Step 7 – Create YOLO-Based Detection Script

> This will replace or augment `ai_detect.py`.

1. Create a new script:

   ```text
   C:\HomeGuard\yolo_detect.py
   ```

2. Paste:

   ```python
   from ultralytics import YOLO
   import cv2
   import datetime
   import os
   import requests

   # Path to your trained model
   model_path = r"C:\HomeGuard\models\homeguard_yolov8n\weights\best.pt"
   model = YOLO(model_path)

   rtsp_url = "rtsp://192.168.20.2:554/stream"
   output_dir = r"C:\HomeGuard\footage"
   webhook_url = "http://192.168.30.10:5000/alert"  # same alert server as before

   camera = cv2.VideoCapture(rtsp_url)

   # Minimum confidence to treat a detection as valid
   MIN_CONF = 0.5

   while True:
       ret, frame = camera.read()
       if not ret:
           break

       # Run YOLO inference
       results = model(frame, verbose=False)

       detections_found = False
       labels = []

       for r in results:
           boxes = r.boxes
           for box in boxes:
               conf = float(box.conf[0].item())
               cls_id = int(box.cls[0].item())
               if conf < MIN_CONF:
                   continue
               class_name = model.names[cls_id]
               detections_found = True
               labels.append(f"{class_name}:{conf:.2f}")

       if detections_found:
           timestamp = datetime.datetime.now().strftime("%Y%m%d_%H%M%S")
           filename = os.path.join(output_dir, f"yolo_{timestamp}.jpg")
           cv2.imwrite(filename, frame)

           # Build event message
           label_str = ", ".join(labels)
           payload = {
               "event": f"YOLO Detected: {label_str}",
               "time": timestamp,
               "file": filename
           }

           try:
               requests.post(webhook_url, json=payload, timeout=3)
           except Exception as e:
               print(f"Failed to send webhook: {e}")
   ```

3. Save the file.

---

## Step 8 – Test YOLO Detection

1. Start your alert server (if not already running as a service):

   ```powershell
   cd C:\HomeGuard
   python .\alert_server.py
   ```

   *(Or confirm the service handling it is running.)*

2. In another PowerShell window, activate YOLO env and run:

   ```powershell
   cd C:\HomeGuard
   .\yolo-env\Scripts\Activate.ps1
   python .\yolo_detect.py
   ```

3. Stand in front of the camera, hold a package, or create scenarios matching your labels.

4. After a minute, stop with `Ctrl + C`.

5. Check for YOLO detections:

   ```powershell
   Get-ChildItem "C:\HomeGuard\footage" | Where-Object { $_.Name -like "yolo_*.jpg" }
   Get-Content "C:\HomeGuard\logs\alerts.log" -Tail 20
   ```

✅ Expected:

* `yolo_*.jpg` files saved.
* `alerts.log` entries like: `YOLO Detected: person:0.87, package:0.78`.

📸 Screenshot: YOLO detection images and log entries.

---

## Step 9 – Integrate YOLO into Production Flow

> Decide if YOLO **replaces** the Haar cascade or runs **in parallel**.

### Option A – Replace Haar with YOLO

1. Disable `ai_detect.py` scheduled usage and switch to `yolo_detect.py`.

2. Update any service or scheduled task that pointed to `ai_detect.py` to now run:

   ```powershell
   python C:\HomeGuard\yolo_detect.py
   ```

3. (Optional) Remove Haar-based script or keep as fallback.

### Option B – Run YOLO Only on Haar Triggers (Advanced)

> Not fully scripted here, but general idea:

* Keep Haar motion/face detection lightweight.
* When Haar detects something, call a small script to grab a few frames and run YOLO on them for classification.

*(You can later extend this doc if you implement this hybrid mode.)*

---

## Step 10 – Part 11 Verification Checklist

* [ ] YOLO environment (`yolo-env`) created and `ultralytics` installed.
* [ ] Dataset built from real footage and labeled via LabelImg.
* [ ] `homeguard.yaml` dataset config file created and used for training.
* [ ] Training completed successfully; `best.pt` exists.
* [ ] `yolo_detect.py` runs and logs detections to `alerts.log`.
* [ ] Detections reflect your custom labels (`person`, `package`, etc.).
* [ ] (If desired) YOLO is now the primary detection engine in your production pipeline.

---





