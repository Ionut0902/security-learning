## Bandit Level 20 → 21

**Challenge:** Retrieve the password for `bandit21` using the setuid binary `./suconnect`, which connects to `localhost` on a specified port, reads a line of input, and returns the next level's password if it matches the current password for `bandit20`.

**Problem:** Nothing is listening on `localhost` by default, and a single foreground shell cannot simultaneously host a listening server and run `./suconnect`.

**Solution:**
```bash
echo "<BANDIT20_PASSWORD>" | nc -l -p 54321 &
./suconnect 54321
```

**What I learned:** Unix job control (`&`) runs a process in the background while keeping the shell free for foreground commands. Piping `echo` into `nc -l -p` sets up an automated local TCP listener that immediately sends the required password once `./suconnect` connects.
