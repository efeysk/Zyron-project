# 🚀 Ubuntu 22.04 Live Container Engine

<p align="center">
  <img src="https://img.shields.io/badge/Ubuntu-22.04-E95420?style=for-the-badge&logo=ubuntu&logoColor=white">
  <img src="https://img.shields.io/badge/Node.js-Ready-339933?style=for-the-badge&logo=node.js&logoColor=white">
  <img src="https://img.shields.io/badge/PRoot-Container-blue?style=for-the-badge">
  <img src="https://img.shields.io/badge/WebSocket-Realtime-success?style=for-the-badge">
</p>

<p align="center">
  A lightweight Ubuntu 22.04 container environment accessible directly from your browser.
  <br>
  Tarayıcı üzerinden erişilebilen hafif Ubuntu 22.04 container ortamı.
</p>

---

## 📖 Overview | Genel Bakış

### 🇬🇧 English

This project automatically downloads and configures a complete Ubuntu 22.04 root filesystem using PRoot and provides a real-time web-based terminal interface.

Perfect for:

* Cloud environments
* Online IDE systems
* Development sandboxes
* Educational projects
* Browser-based Linux access

### 🇹🇷 Türkçe

Bu proje PRoot kullanarak Ubuntu 22.04 rootfs dosyalarını otomatik indirir, yapılandırır ve gerçek zamanlı web terminali sunar.

Şunlar için idealdir:

* Bulut sunucular
* Online IDE sistemleri
* Geliştirme ortamları
* Eğitim projeleri
* Tarayıcı üzerinden Linux erişimi

---

# ✨ Features | Özellikler

| Feature                  | Description                       |
| ------------------------ | --------------------------------- |
| 🐧 Ubuntu 22.04 LTS      | Official Ubuntu Base RootFS       |
| ⚡ Automatic Installation | Auto-download & extraction        |
| 🌐 Browser Terminal      | Access Ubuntu from any browser    |
| 🔄 Restart Environment   | One-click environment restart     |
| 🎨 ANSI Color Support    | Full terminal color support       |
| 📡 WebSocket Powered     | Real-time communication           |
| 🛡️ PRoot Isolation      | No root privileges required       |
| 🧹 Auto Recovery         | Detects and repairs broken rootfs |

---

# 📂 Project Structure

```text
project/
│
├── server.js
├── bin/
│   └── proot
│
├── ubuntu-22-rootfs/
│
└── ubuntu-rootfs.tar.gz
```

---

# 📦 Requirements | Gereksinimler

### English

* Node.js 18+
* Linux VPS / Server
* Internet Connection
* tar package

### Türkçe

* Node.js 18+
* Linux VPS / Sunucu
* İnternet Bağlantısı
* tar paketi

---

# ⚙️ Installation | Kurulum

## 1. Clone Repository

```bash
git clone https://github.com/yourname/ubuntu-live-container.git
cd ubuntu-live-container
```

## 2. Install Dependencies

```bash
npm install ws
```

## 3. Start Service

```bash
node server.js
```

Default Port:

```text
7860
```

Custom Port:

```bash
PORT=3000 node server.js
```

---

# 🚀 First Launch

### English

On the first startup the application will:

1. Download PRoot
2. Download Ubuntu 22.04 RootFS
3. Extract RootFS
4. Configure Environment
5. Launch Web Terminal

### Türkçe

İlk çalıştırmada sistem:

1. PRoot dosyasını indirir
2. Ubuntu 22.04 RootFS'i indirir
3. RootFS'i çıkarır
4. Ortamı yapılandırır
5. Web terminalini başlatır

---

# 🌐 Access

Open your browser:

```text
http://YOUR_SERVER_IP:7860
```

Example:

```text
http://192.168.1.10:7860
```

---

# 💻 Example Commands

```bash
apt update
apt upgrade -y

uname -a

neofetch

python3 --version

node -v
```

---

# 🔧 Running As Systemd Service

Create service file:

```bash
sudo nano /etc/systemd/system/ubuntu-web.service
```

Service configuration:

```ini
[Unit]
Description=Ubuntu Web Container Service
After=network.target

[Service]
Type=simple
User=root
WorkingDirectory=/opt/ubuntu-live-container
ExecStart=/usr/bin/node server.js
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

Enable service:

```bash
sudo systemctl daemon-reload
sudo systemctl enable ubuntu-web
sudo systemctl start ubuntu-web
```

Check status:

```bash
sudo systemctl status ubuntu-web
```

View logs:

```bash
journalctl -u ubuntu-web -f
```

---

# 🔒 Security Notice | Güvenlik Uyarısı

### English

This application provides direct shell access to users.

For production deployments:

* Use authentication
* Put behind Nginx / Cloudflare
* Restrict public access
* Configure firewall rules

### Türkçe

Bu uygulama kullanıcılara doğrudan terminal erişimi sağlar.

Canlı ortamda kullanırken:

* Kimlik doğrulama ekleyin
* Nginx veya Cloudflare arkasında çalıştırın
* Herkese açık erişimi kısıtlayın
* Güvenlik duvarı kullanın

---

# 👨‍💻 Author

**[efeysk](https://github.com/efeysk)**

Built with:

* Node.js
* WebSocket
* PRoot
* Ubuntu 22.04 LTS

---

<p align="center">
Made with ❤️ for Linux & Web Terminal Enthusiasts
</p>

*This README created with ChatGPT*
