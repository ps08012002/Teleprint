# 🖨️ STB ARM USB Print Server + Telegram Bot

> Dokumentasi konfigurasi **STB ARM64 (aarch64)** sebagai  
> **USB Print Server (CUPS – driverless)** dan **Telegram Bot untuk print otomatis**

---

## 📌 Overview

Dokumen ini menjelaskan langkah-langkah untuk mengubah **STB Ambiant ARM64** menjadi:

- ✅ USB Print Server (menggunakan **CUPS & IPP Everywhere**)
- 🤖 Telegram Bot untuk mencetak dokumen secara otomatis

**Contoh printer yang digunakan:**  
- Epson L3110

---

## 🖥️ System Requirements

- Linux STB (ARM64 / aarch64)
- USB Printer (mendukung **IPP Everywhere**)
- Koneksi Internet
- Akun Telegram

---

## 🏁 Getting Started

### 🔧 Install Required Packages

```bash
apt update
apt install cups cups-client cups-filters ipp-usb \
            python3 python3-venv python3-full -y
```

### ▶️ Enable Services

```bash
systemctl enable cups
systemctl start cups

systemctl enable ipp-usb
systemctl start ipp-usb
```

---

## 🖨️ CUPS Setup (USB – Driverless)

### 1️⃣ Edit Konfigurasi CUPS

```bash
nano /etc/cups/cupsd.conf
```

### 2️⃣ Lakukan Perubahan Berikut

#### 🔹 Listen Port
```conf
Listen localhost:631
```
⬇️ Ubah menjadi:
```conf
Port 631
```

---

#### 🔹 Enable Printer Browsing
```conf
Browsing No
```
⬇️ Ubah menjadi:
```conf
Browsing On
```

---

#### 🔹 Allow Local Network Access

```conf
<Location />
  Order allow,deny
  Allow @LOCAL
</Location>

<Location /admin>
  AuthType Default
  Require user @SYSTEM
  Order allow,deny
  Allow @LOCAL
</Location>
```

---

### 3️⃣ Restart CUPS

```bash
systemctl restart cups
```

---

### 4️⃣ Install Printer Driver

#### Canon / Epson
```bash
apt install printer-driver-gutenprint -y
```

#### HP
```bash
apt install hplip -y
```

#### Client / Windows Discovery
```bash
apt install avahi-daemon -y
systemctl enable avahi-daemon
```

---

## 🤖 Telegram Bot Setup

### 📂 Create Project Directory

```bash
mkdir -p /teleprint
cd /teleprint
```

---

### 🐍 Create Python Virtual Environment

```bash
python3 -m venv venv
source venv/bin/activate
```

---

### 📦 Install Dependencies

```bash
pip install --upgrade pip
pip install python-telegram-bot==20.7
```

---

## 📜 Telegram Bot Script

File: `/teleprint/main.py`

```python
# (script omitted for brevity – same as sebelumnya)
```

---

## 🚀 Starting Program

```bash
source /teleprint/venv/bin/activate
python /teleprint/main.py
```

---

## ⚙️ Systemd Service

```ini
[Unit]
Description=Telegram Print Bot
After=network.target cups.service

[Service]
ExecStart=/teleprint/venv/bin/python /teleprint/main.py
WorkingDirectory=/teleprint
Restart=always
User=root

[Install]
WantedBy=multi-user.target
```

---

## ❤️ Credits

**Built with ❤️ by Team IT Kosmesia**
