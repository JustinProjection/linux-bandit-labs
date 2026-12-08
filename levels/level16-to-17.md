# 🚩 Bandit Level 16 → Level 17

### **Objective**

Scan `localhost` across ports `31000` to `32000` to discover open services, identify which port speaks **SSL/TLS**, submit the `bandit16` password to retrieve the private SSH key for `bandit17`, and use that key to authenticate into the next level.

---

### **Key Concepts Covered**

* **Port Range Scanning (`nmap -p`):** Sweeping a large range of ports to filter out closed services and isolate active listeners.
* **Service & Protocol Enumeration (`nmap -A`):** Probing open ports to identify which services enforce SSL/TLS encryption versus simple echo traps.
* **Quiet TLS Client Interaction (`openssl s_client -quiet`):** Suppressing verbose TLS handshake clutter so only application-level responses appear.
* **SSH Key Validation & Permissions (`file`, `chmod 600`):** Verifying private key formatting and enforcing strict owner-only read/write permissions.
* **Client-Side Pivoting:** Handling server-side SSH restrictions (`localhost` loopback blocks) by transferring the private key to the local machine to initiate a direct external SSH session.

---

### **Step-by-Step Solution & Methodology**

#### **1. Scanning the Port Range (`31000–32000`)**

First, I scanned `localhost` (`127.0.0.1`) across the entire target range to see which ports were actively listening:

```bash
nmap -p 31000-32000 127.0.0.1

```

*Output:*

```text
Starting Nmap 7.98 ( https://nmap.org ) at 2026-12-08 02:24 +0000
Nmap scan report for localhost (127.0.0.1)
Host is up (0.00012s latency).
Not shown: 996 closed tcp ports (conn-refused)
PORT      STATE SERVICE
31046/tcp open  unknown
31518/tcp open  unknown
31691/tcp open  unknown
31790/tcp open  unknown
31960/tcp open  unknown

```

This narrowed 1,000 ports down to just **5 open ports**.

---

#### **2. Identifying the SSL/TLS Port**

Next, I ran an aggressive service scan (`-A`) specifically against those 5 open ports to determine which ones spoke SSL/TLS:

```bash
nmap -p 31046,31518,31691,31790,31960 -A localhost

```

From the enumeration results, port **`31790`** was identified as the active SSL/TLS service.

---

#### **3. Connecting via OpenSSL & Retrieving the Private Key**

I connected to port `31790` using `openssl s_client`. I added the `-quiet` flag so the terminal wouldn't flood with verbose certificate and handshake details, keeping the output clean:

```bash
openssl s_client -connect localhost:31790 -quiet

```

Once connected, I submitted the `bandit16` password. The server verified it (`Correct!`) and returned an **OpenSSH Private Key**—the digital identity needed to log into `bandit17`:

```text
Correct!
-----BEGIN OPENSSH PRIVATE KEY-----
b3BlbnNzaC1rZXktdjEAAAAABG5vbmUAAAA...
-----END OPENSSH PRIVATE KEY-----

```

---

#### **4. Troubleshooting the `localhost` SSH Block**

Initially, I saved the private key inside a temporary directory on the Bandit server (`/tmp/b17/bandit17.key`), set its permissions to `chmod 600`, and attempted to SSH into `bandit17@localhost -p 2220`.

However, the server blocked the connection with the following notice:

```text
!!! You are trying to log into this SSH server from localhost.
!!! Connecting from/to localhost is blocked to conserve resources.
!!! Please log out and log in again, directly from your client machine.

```

Because OverTheWire blocks loopback SSH connections to conserve server resources, I exited the Bandit session to pivot back to my own client machine.

---

#### **5. Setting Up the Key Locally & Logging Into `bandit17**`

On my local client machine:

1. **Created and saved the private key file:**
```bash
nano ~/bandit_17.key

```


*(Pasted the full `-----BEGIN OPENSSH PRIVATE KEY-----` block and saved).*
2. **Verified the key format:**
I used the `file` command to confirm the system recognized it as a valid OpenSSH private key:
```bash
file ~/bandit_17.key

```


*Output:*
```text
bandit_17.key: OpenSSH private key

```


3. **Restricted file permissions (`chmod 600`):**
To ensure only my user account had read and write permissions (a strict requirement for SSH clients):
```bash
chmod 600 ~/bandit_17.key

```


4. **Connected directly to `bandit17`:**
```bash
ssh -i ~/bandit_17.key bandit17@bandit.labs.overthewire.org -p 2220

```


5. **Retrieved the `bandit17` password:**
Once logged in, I read the password file for future reference:
```bash
cat /etc/bandit_pass/bandit17

```



