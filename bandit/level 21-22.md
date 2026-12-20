## Bandit Level 21 → 22

**Challenge:** Retrieve the password for `bandit22` by inspecting a scheduled cron job in `/etc/cron.d/` that runs automatically under `bandit22`'s privileges.

**Problem:** The `bandit21` user cannot read `/etc/bandit_pass/bandit22` directly, and the password is copied to a randomly named file inside `/tmp/`.

**Solution:**
```bash
ls -la /etc/cron.d/
cat /etc/cron.d/cronjob_bandit22
ls -la /usr/bin/cronjob_bandit22.sh
cat /usr/bin/cronjob_bandit22.sh
cat /tmp/t7O6lds9S0RqQh9aMcz6ShpAoZKF7fgv
```

**What I learned:** System cron jobs in `/etc/cron.d/` show both the schedule and the user running each script. Because `/usr/bin/cronjob_bandit22.sh` had `rwxr-x---` (`750`) permissions owned by `bandit22:bandit21`, I could read the script and discover where it wrote the output. Using a random filename in `/tmp/` (*security through obscurity*) failed to protect the secret once the script revealed the path, and `chmod 644` (`-rw-r--r--`) made the file readable by everyone on the system.
