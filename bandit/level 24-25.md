## Bandit Level 24 → 25

**Challenge:** Retrieve the password for `bandit25` by brute-forcing a daemon listening on `localhost` port `30002` that accepts the `bandit24` password followed by a 4-digit PIN (`0000`–`9999`).

**Problem:** Testing 10,000 combinations manually is impractical, and `/home/bandit24` is not writable. In addition, `nc` only forwards raw text and cannot execute code directly, so the combinations must be generated separately and piped into it in the exact `password PIN` format with leading zeros.

**Solution:**
```bash
mkdir /tmp/<WORKDIR>
cd /tmp/<WORKDIR>

nano <SCRIPT>.py
# Content of <SCRIPT>.py:
# for i in range(10000):
#     cod = str(i).zfill(4)
#     print("<BANDIT24_PASSWORD>", cod)

python3 <SCRIPT>.py | head
python3 <SCRIPT>.py | nc localhost 30002
# Optionally filter failed responses with `| grep -v "<ERROR_TEXT>"` or save output with `> results.txt`
```

**What I learned:** Netcat (`nc`) acts purely as a network pipe—it takes only the host and port as arguments and forwards whatever arrives on standard input. Generating all 10,000 candidates in Python with `range(10000)` and `.zfill(4)` preserves required leading zeros (`0000`–`0099`), and `print(a, b)` automatically separates the two values with a single space and a newline. Quoting string literals is required in Python so the password is treated as text rather than a variable name, and testing the generator with `| head` before piping into `nc` catches formatting bugs early.
