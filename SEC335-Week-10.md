# 10.1 - 10.2
## Finding Misconfigured File Permissions

- **SUID files**
  ```bash
  find / -type f -perm -u=s 2>/dev/null


* **Globally writable files**

  ```bash
  find / -type f -perm -o=w 2>/dev/null
  ```

Notes:

* `2>/dev/null` hides permission errors.
* `-type f` limits results to regular files.
* `-not -path "/sys/*"` skips noisy paths (e.g., `/sys`).
* `-maxdepth X` limits search depth (e.g., `-maxdepth 3`).
* Scope searches by starting dir, e.g.:

  ```bash
  find /etc -type f -perm -o+w 2>/dev/null
  ```

# Reflection 10.2 



