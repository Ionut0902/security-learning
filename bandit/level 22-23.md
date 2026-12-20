## Bandit Level 22 → 23

**Challenge:** Retrieve the password for `bandit23` by analyzing a cron job script in `/usr/bin/cronjob_bandit23.sh` that writes the password to a file inside `/tmp/` named after an MD5 hash.

**Problem:** The script computes the target filename dynamically using `whoami` (`echo I am user $myname | md5sum | cut -d ' ' -f 1`). Running it directly as `bandit22` produces the wrong filename hash, and `bandit22` lacks permissions to read `/etc/bandit_pass/bandit23` or overwrite the output file created by `bandit23`.

**Solution:**
```bash
cat /etc/cron.d/cronjob_bandit23
cat /usr/bin/cronjob_bandit23.sh
echo I am user bandit23 | md5sum | cut -d ' ' -f 1
cat /tmp/<TARGET_MD5_HASH>
```

**What I learned:** Command substitution (`$(...)`) lets scripts dynamically build filenames at runtime, and `cut -d ' ' -f 1` isolates the hash from `md5sum`'s output. Because the cron job executes as `bandit23`, I only needed to substitute `bandit23` in place of `$(whoami)` and reproduce the exact `echo` string (keeping its trailing newline) to compute the hash and read the existing output file. Hashing a predictable string with MD5 does not provide real security (*security through obscurity*).
