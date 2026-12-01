## Bandit Level 16 → 17

**Challenge:** Retrieve the credentials for the next level by submitting the current password to a port on `localhost` in the `31000–32000` range that speaks SSL/TLS.

**Problem:** A basic port scan only shows open ports without identifying encryption, and `netcat` sends plaintext rather than establishing a TLS handshake. Also, leaving a private key in `/tmp` on a shared remote server is unnecessary when you can save it locally.

**Solution:**
```bash
nmap -p 31000-32000 -sV localhost
openssl s_client -connect localhost:<SSL_PORT>
# Copy the returned RSA private key and exit the remote session
exit
nano private_key
chmod 600 private_key
ssh -i private_key bandit17@bandit.labs.overthewire.org -p 2220
```

**What I learned:** `nmap -sV` probes open ports to detect services running SSL/TLS, while `openssl s_client` establishes the encrypted connection needed to interact with them. Saving the private key locally (`private_key`) with restricted permissions (`chmod 600`) keeps the remote `/tmp` directory clean and allows direct authentication to the next level.
