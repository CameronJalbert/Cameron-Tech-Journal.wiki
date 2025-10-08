<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Password Cracking — Linear Runbook</h1>
<hr>
<h2>1. Files (grab)</h2>
<pre><code class="language-bash"># pull last 3 lines as in lab
ssh peregrin.took@10.0.5.21 'tail -n 3 /etc/passwd'  &gt; etc_passwd.txt
ssh root@10.0.5.21            'tail -n 3 /etc/shadow' &gt; etc_shadow.txt

# or scp if you already have access
scp peregrin.took@10.0.5.21:/etc/passwd ./etc_passwd.txt
scp root@10.0.5.21:/etc/shadow  ./etc_shadow.txt
</code></pre>
<hr>
<h2>2. Galadriel — exact shadow entry (use this)</h2>
<pre><code>galadriel:$6$rounds=1000$poPWvLT/CfA/sxS/$lHbu1oMqRV2aM18fkFPbJw25U2.POqhonSmaUpbzPIPVKl2IxS86Qq8q9v3fYu5Y6qlWwbmqekbL3g1vtPmlQ/:19143:0:99999:7:::
</code></pre>
<p><strong>Parsed (explicit)</strong></p>
<ul>
<li>
<p><strong>Algorithm id:</strong> <code inline="">$6$</code></p>
</li>
<li>
<p><strong>Rounds:</strong> <code inline="">1000</code></p>
</li>
<li>
<p><strong>Salt:</strong> <code inline="">poPWvLT/CfA/sxS/</code></p>
</li>
<li>
<p><strong>Hashed(salt+password):</strong> <code inline="">lHbu1oMqRV2aM18fkFPbJw25U2.POqhonSmaUpbzPIPVKl2IxS86Qq8q9v3fYu5Y6qlWwbmqekbL3g1vtPmlQ/</code></p>
</li>
</ul>
<blockquote>
<p>Full salt spec to use for verification:<br>
<code inline="">$6$rounds=1000$poPWvLT/CfA/sxS/</code></p>
</blockquote>
<hr>
<h2>3. Create JtR input (<code inline="">unshadow</code>)</h2>
<pre><code class="language-bash">unshadow etc_passwd.txt etc_shadow.txt &gt; unshadowed.txt
</code></pre>
<hr>
<h2>4. John the Ripper (commands used in lab)</h2>
<pre><code class="language-bash"># example from lab repo path
john --wordlist=/home/champuser/sec335/rockyou.txt --format=sha512crypt unshadowed.txt

# show results
john --show unshadowed.txt
</code></pre>
<hr>
<h2>5. Hashcat (commands used in lab)</h2>
<pre><code class="language-bash"># mode 1800 = sha512crypt
hashcat -m 1800 -a 0 -o outputd.txt unshadowed.txt /home/champuser/sec335/rockyou.txt

# show cracked
hashcat -m 1800 --show unshadowed.txt
</code></pre>
<hr>
<h2>6. Verify a guess (recreate hash) — Python <code inline="">crypt</code></h2>
<pre><code class="language-bash">python3 - &lt;&lt;'PY'
import crypt
salt_spec = "$6$rounds=1000$poPWvLT/CfA/sxS/"
print(crypt.crypt("GUESSPASSWORD", salt_spec))
PY
</code></pre>
<p>Replace <code inline="">GUESSPASSWORD</code> with the candidate. Output will match the stored <code inline="">$6$...$...</code> string if correct.</p>
<hr>
<h2>7. Quick extraction one-liners (copy/paste)</h2>
<pre><code class="language-bash"># salt (handles rounds= present)
awk -F: '/^galadriel:/{ split($2,a,"\\$"); print a[4] }' etc_shadow.txt

# hash
awk -F: '/^galadriel:/{ split($2,a,"\\$"); print a[5] }' etc_shadow.txt

# full parsed line (algo rounds salt hash)
awk -F: '/^galadriel:/{ split($2,a,"\\$"); if(a[3] ~ /^rounds=/){ print a[2],a[3],a[4],a[5] } else { print a[2],"rounds=default",a[3],a[4] } }' etc_shadow.txt
</code></pre>
<hr>
<h2>8. Minimal screenshot instructions (terminal output to screenshot)</h2>
<pre><code class="language-bash"># produce the parsed output to screenshot (single command)
awk -F: '/^galadriel:/{ split($2,a,"\\$"); if(a[3] ~ /^rounds=/){ printf("User: galadriel\nAlgo: $%s$\nRounds: %s\nSalt: %s\nHash: %s\n", a[2], a[3], a[4], a[5]) } else { printf("User: galadriel\nAlgo: $%s$\nRounds: default\nSalt: %s\nHash: %s\n", a[2], a[3], a[4]) } }' etc_shadow.txt
</code></pre>
<p>Take a screenshot of the terminal output and label the salt and hash in the image if required.</p>
<hr>
<h2>9. Hidden password table (use <code inline="">&lt;details&gt;</code> in wiki)</h2>

Username | Password | Service
-- | -- | --
bilbo | Rivendell107 | http
bilbo.baggins | Frodo2013 | ssh
frodo | 1Brandywine | http
frodo.baggins | Strider2020 | ssh
pippin | adminPippin | http
peregrin.took | 28Peregrin | ssh
samwise | RosieRosie | http
samwise.gamgee | Mallorn79 | ssh
gandalf.grey | gandalfrockyou | ssh
boromir | BoRomir2000Z | ssh


<hr>
<h2>Detail sections (expandable)</h2>
<ul>
<li>
<p><code inline="">/etc/shadow</code> field format: <code inline="">username:$id$[rounds=N$]salt$hash:...</code></p>
</li>
<li>
<p><code inline="">$6$</code> =&gt; sha512crypt. <code inline="">rounds=1000</code> means 1,000 iterations.</p>
</li>
<li>
<p>Salt characters use the crypt base64 alphabet (<code inline="">A-Za-z0-9./</code>).</p>
</li>
</ul>
<ul>
<li>
<p><code inline="">--wordlist=PATH</code> supply list.</p>
</li>
<li>
<p><code inline="">--format=sha512crypt</code> enforce format.</p>
</li>
<li>
<p><code inline="">--show</code> to display cracked pairs.</p>
</li>
<li>
<p><code inline="">--fork=N</code> to parallelize CPU work.</p>
</li>
</ul>
<ul>
<li>
<p><code inline="">-m 1800</code> sha512crypt.</p>
</li>
<li>
<p><code inline="">-a 0</code> straight wordlist attack.</p>
</li>
<li>
<p><code inline="">-o OUT</code> save cracked results.</p>
</li>
<li>
<p><code inline="">--show</code> display cracked lines.</p>
</li>
</ul>
<ul>
<li>
<p><code inline="">rounds=1000</code> = 1000 internal iterations.</p>
</li>
<li>
<p>Increase rounds on production systems; for cracking, higher rounds slow attackers.</p>
</li>
</ul>
<hr>

</body>
</html>