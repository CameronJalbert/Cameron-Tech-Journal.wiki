
# Commands used (lab) — exact commands and snippets
````markdown
## Acquire / copy excerpts
```bash
ssh peregrin.took@10.0.5.21 'tail -n 3 /etc/passwd'  > etc_passwd.txt
ssh root@10.0.5.21            'tail -n 3 /etc/shadow' > etc_shadow.txt

# scp examples shown in lab screenshots
scp root@10.0.5.21:/etc/shadow ./etc_shadow.txt
scp peregrin.took@10.0.5.21:/etc/passwd ./etc_passwd.txt
````

## Inspect files (terminal)

```bash
tail -n 3 /etc/passwd
tail -n 3 /etc/shadow
cat etc_passwd.txt
cat etc_shadow.txt
```

## Extract / parse Galadriel fields (one-liners used)

```bash
# salt (handles rounds= present)
awk -F: '/^galadriel:/{ split($2,a,"\\$"); print a[4] }' etc_shadow.txt

# hash
awk -F: '/^galadriel:/{ split($2,a,"\\$"); print a[5] }' etc_shadow.txt

# parse and show algo, rounds, salt, hash
awk -F: '/^galadriel:/{
  split($2,a,"\\$");
  if(a[3] ~ /^rounds=/){ print "algo="$a[2], "rounds="a[3], "salt="a[4], "hash="a[5] }
  else { print "algo="$a[2], "rounds=default", "salt="a[3], "hash="a[4] }
}' etc_shadow.txt
```

**Galadriel full entry (from lab)**

```
galadriel:$6$rounds=1000$poPWvLT/CfA/sxS/$lHbu1oMqRV2aM18fkFPbJw25U2.POqhonSmaUpbzPIPVKl2IxS86Qq8q9v3fYu5Y6qlWwbmqekbL3g1vtPmlQ/:19143:0:99999:7:::
```

## Prepare cracking input

```bash
unshadow etc_passwd.txt etc_shadow.txt > unshadowed.txt
head -n 6 unshadowed.txt
```

## John the Ripper (commands from lab)

```bash
john --wordlist=/home/champuser/sec335/rockyou.txt --format=sha512crypt unshadowed.txt
john --show unshadowed.txt
john --status
```

## Hashcat (commands from lab)

```bash
# mode 1800 = sha512crypt
hashcat -m 1800 -a 0 -o outputd.txt unshadowed.txt /home/champuser/sec335/rockyou.txt
hashcat -m 1800 --show unshadowed.txt
```

## Python verification / recreate hash (examples shown)

```bash
# builtin crypt
python3 - <<'PY'
import crypt
print(crypt.crypt("GUESSPASSWORD","$6$rounds=1000$poPWvLT/CfA/sxS/"))
PY

# passlib example (used in lab screenshots)
python3 - <<'PY'
from passlib.hash import sha512_crypt
print(sha512_crypt.hash("BoRomir2000Z", salt="UvKLGar/VwtqFGCE", rounds=1000))
PY
```

## Small utilities referenced

```bash
# inspect SecLists folder (lab required)
ls -la /usr/share/seclists/Passwords/Common-Credentials
tree -L 2 /usr/share/seclists/Passwords/Common-Credentials

# sample random lines from a wordlist
shuf -n 10 /usr/share/wordlists/rockyou.txt
```

---

# What was learned (concise points)

* **Hash type:** `$6$` in `/etc/shadow` = **sha512crypt (glibc/libxcrypt)**.
* **Rounds meaning:** `rounds=1000` tells the sha512-crypt routine to iterate 1,000 internal rounds when deriving the stored hash; higher rounds slow offline cracking.
* **Salt purpose:** `poPWvLT/CfA/sxS/` is a per-account random salt stored in the shadow field; it prevents reuse of precomputed rainbow tables and makes identical passwords produce different hashes.
* **Full verification string:** use the salt spec `$6$rounds=1000$poPWvLT/CfA/sxS/` to recreate/verify candidate passwords with `crypt` or `passlib`.
* **unshadow is required:** `unshadow` merges `/etc/passwd` + `/etc/shadow` into a file John/Hashcat can consume and lets tools map cracked hashes to usernames.
* **Tool mappings:** John auto-detects `sha512crypt` (use `--format=sha512crypt` to force). Hashcat uses **mode `1800`** for sha512crypt.
* **Practical cracking workflow used:** start with targeted/smaller wordlists (common credentials), escalate to `rockyou.txt`. Results shown in lab came from running John/Hashcat with `rockyou.txt`.
* **Performance notes:** `sha512crypt` with iterations is intentionally slow; GPUs help (hashcat) but increasing `rounds` reduces cracking throughput.
* **Security takeaway:** salted + iterated sha512 is stronger than unsalted/MD5, but modern best practice is memory-hard algorithms (bcrypt/Argon2) and large iteration/work factors plus strong passwords.
* **Operational risk:** possession of `/etc/shadow` + wordlists + cracking tools enables offline attack — protect shadow files and limit root access.

---

<details>
<summary>Extra: quick mappings & short reminders</summary>

* `/etc/shadow` format: `username:$id$[rounds=N$]salt$hash:...`
* `$1$` = MD5, `$5$` = sha256crypt, `$6$` = sha512crypt.
* Hashcat mode → `$6$` = `-m 1800`.
* John format name = `sha512crypt` (or auto-detect).
* To verify candidate quickly use Python `crypt` (builtin) or `passlib.sha512_crypt.verify`.

</details>
```

<details>
<summary>Passwords (click to expand)</summary>

| Username         | Password           | Service |
|------------------|--------------------|---------|
| bilbo            | Rivendell107       | http    |
| bilbo.baggins    | Frodo2013          | ssh     |
| frodo            | 1Brandywine        | http    |
| frodo.baggins    | Strider2020        | ssh     |
| pippin           | adminPippin        | http    |
| peregrin.took    | 28Peregrin         | ssh     |
| samwise          | RosieRosie         | http    |
| samwise.gamgee   | Mallorn79          | ssh     |
| gandalf.grey     | gandalfrockyou     | ssh     |
| galadriel        | galadrielarwen111  | ssh     |
| boromir          | BoRomir2000Z       | ssh     |

</details>
