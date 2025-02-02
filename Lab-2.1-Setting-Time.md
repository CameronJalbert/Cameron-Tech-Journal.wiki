

# Tech Journal Entry - Lab 2.1: Standardizing on Time

## **Overview**
Time inconsistencies across different systems make it difficult to correlate logs effectively. This lab ensures that timestamps in syslogs include timezone and year information, improving log fidelity.

---

## **1. Configuring RW01**
By default, **rsyslog** on RW01 does not use high-precision timestamps, omitting the timezone and year. To fix this:

### **Steps:**
1. Open the **rsyslog configuration file**:
   ```sh
   sudo nano /etc/rsyslog.conf
   ```
2. Locate the following line:
   ```sh
   #$ActionFileDefaultTemplate RSYSLOG_TraditionalFileFormat
   ```
3. **Comment it out** (if not already):
   ```sh
   # $ActionFileDefaultTemplate RSYSLOG_TraditionalFileFormat
   ```
4. Restart rsyslog:
   ```sh
   sudo systemctl restart rsyslog
   ```



---

## **2. Configuring Web01 and Log01**
Both Web01 and Log01 require the same configuration changes as RW01, but the **rsyslog.conf** line might be slightly different.

### **Steps for Web01 & Log01:**
1. Edit the rsyslog configuration:
   ```sh
   sudo nano /etc/rsyslog.conf
   ```
2. Find and **comment out** any line similar to:
   ```sh
   $ActionFileDefaultTemplate RSYSLOG_TraditionalFileFormat
   ```
3. Restart rsyslog:
   ```sh
   sudo systemctl restart rsyslog
   ```



---

## **3. Time Settings for Various Operating Systems**
### **Ubuntu (Debian-based)**
- To ensure logs have **complete timestamps** with timezone:
  ```sh
  sudo nano /etc/rsyslog.conf
  ```
  - Uncomment or add:
    ```sh
    $ActionFileDefaultTemplate RSYSLOG_FileFormat
    ```
  - Restart rsyslog:
    ```sh
    sudo systemctl restart rsyslog
    ```

### **Rocky Linux (RHEL-based)**
- **Enhancing logs with full timestamp details:**
  ```sh
  sudo nano /etc/rsyslog.conf
  ```
  - Ensure the following is enabled:
    ```sh
    $ActionFileDefaultTemplate RSYSLOG_FileFormat
    ```
  - Restart rsyslog:
    ```sh
    sudo systemctl restart rsyslog
    ```

