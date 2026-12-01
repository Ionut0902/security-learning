## Bandit Level 18 → 19

**Challenge:** Read the password stored in the `readme` file in `bandit18`'s home directory.

**Problem:** The `.bashrc` file was modified to immediately terminate the session (`Byebye!`) as soon as an interactive shell opens.

**Solution:**
```bash
ssh bandit18@bandit.labs.overthewire.org -p 2220 "cat readme"
```

**What I learned:** Passing a command directly as an argument to `ssh` executes it non-interactively and returns the output before `.bashrc` is loaded, bypassing interactive shell restrictions.
