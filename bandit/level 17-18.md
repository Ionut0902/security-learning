## Bandit Level 17 → 18

**Challenge:** Find the password for `bandit18` inside `passwords.new`, which differs from `passwords.old` by only a single changed line.

**Problem:** Reading and comparing both files manually is slow and error-prone.

**Solution:**
```bash
diff passwords.old passwords.new
```

**What I learned:** `diff` compares files line-by-line and immediately isolates modifications (`<` for the original line, `>` for the updated line), which is useful for auditing config files and logs.

---
