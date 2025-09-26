# setup-and-use-firewall
🔹 README.md (Linux – UFW)

Here’s a complete ready-to-use README.md for your GitHub repo:

# 🔐 Task 4-3: Firewall Setup and Usage (Linux – UFW)

## 📌 Objective
The goal of this task was to **configure and test firewall rules on Linux using UFW (Uncomplicated Firewall)** to allow or block network traffic.  
This demonstrates how firewalls filter traffic and protect systems.

---

## ⚙️ Steps Performed

### 1. Checked UFW Installation
```bash
sudo ufw status

2. Enabled the Firewall
sudo ufw enable

3. Viewed Current Rules
sudo ufw status verbose

4. Blocked Inbound Traffic on Port 23 (Telnet)
sudo ufw deny 23/tcp

5. Tested the Rule

Tried connecting via Telnet:

telnet localhost 23


✅ Connection failed → meaning the firewall successfully blocked port 23.

6. Allowed SSH (Port 22)
sudo ufw allow 22/tcp

7. Removed the Test Rule
sudo ufw delete deny 23/tcp

8. Disabled Firewall (Optional, restore original state)
sudo ufw disable

📄 Command Logs (Instead of Screenshots)

Since GUI screenshots are not applicable on Linux, here are the terminal commands and expected outputs.

Example after adding the Telnet rule:

$ sudo ufw status verbose
Status: active
To                         Action      From
--                         ------      ----
23/tcp                     DENY        Anywhere
22/tcp                     ALLOW       Anywhere

📖 Key Learnings

Firewalls control traffic using inbound and outbound rules.

Inbound rules: Control traffic coming into the system.

Outbound rules: Control traffic going out of the system.

Blocking unused/unsafe ports (like Telnet, port 23) strengthens security.

UFW provides a simple interface to manage firewall rules.

🎯 Outcome

Gained hands-on firewall management skills on Linux.

Successfully configured, tested, and documented firewall rules using UFW.

📂 Repository Contents

README.md → Documentation (this file)

/scrrenshots/ → Command outputs photos of firwall.
