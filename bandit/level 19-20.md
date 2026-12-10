## Bandit Level 19 → 20

**Challenge:** Read the password for `bandit20` stored in `/etc/bandit_pass/bandit20` by exploiting a setuid binary (`bandit20-do`) in the home directory.

**Problem:** The `bandit19` user lacks read permissions for `/etc/bandit_pass/bandit20`, and running `./bandit20-do` without arguments only prints usage instructions.

**Solution:**
```bash
ls -la
./bandit20-do cat /etc/bandit_pass/bandit20
```

**What I learned:** A binary with the **SetUID (`s`)** permission bit runs with the privileges of its file owner (`bandit20`) rather than the user executing it (`bandit19`). Passing `cat /etc/bandit_pass/bandit20` as an argument executes the command under `bandit20`'s permissions — a foundational Linux privilege escalation concept.
