Super! Hier ist ein **Bash-Setup-Skript**, das deinen Ubuntu Server vollständig für den Betrieb von **OSOS (OneStack Object Store)** vorbereitet:

---

### 📜 `setup-osos.sh` – vollständiges Setup-Skript

```bash
#!/bin/bash

echo "🚀 Starte Setup für OSOS (OneStack Object Store)..."

# 1. Systemupdate und Essentials
echo "🔧 Update & Basis-Pakete installieren..."
sudo apt update && sudo apt upgrade -y
sudo apt install -y python3 python3-venv python3-pip git curl ufw nginx

# 2. Benutzer anlegen
echo "👤 Erstelle Benutzer 'osos'..."
sudo useradd -m -s /bin/bash osos
sudo passwd osos
sudo usermod -aG sudo osos

# 3. Verzeichnisse anlegen
echo "📁 Erstelle Verzeichnisse..."
sudo mkdir -p /opt/osos
sudo mkdir -p /srv/osos-storage
sudo mkdir -p /etc/osos
sudo mkdir -p /var/log/osos

# 4. Rechte setzen
echo "🔐 Setze Dateiberechtigungen..."
sudo chown -R osos:osos /opt/osos
sudo chown -R osos:osos /srv/osos-storage
sudo chown -R osos:osos /etc/osos
sudo chown -R osos:osos /var/log/osos

# 5. Firewall konfigurieren (optional)
echo "🛡️ Aktiviere UFW Firewall..."
sudo ufw allow OpenSSH
sudo ufw allow 8000    # OSOS API Port
sudo ufw allow 'Nginx Full'
sudo ufw enable

# 6. Python-Umgebung einrichten
echo "🐍 Python-Umgebung für osos konfigurieren..."
sudo -u osos bash -c "
cd ~
python3 -m venv venv
source venv/bin/activate
pip install --upgrade pip
pip install fastapi uvicorn pyyaml python-multipart
"

# 7. Systemdienst vorbereiten
echo "⚙️ Bereite systemd-Dienst vor..."
sudo tee /etc/systemd/system/osos.service > /dev/null <<EOF
[Unit]
Description=OSOS Object Storage API
After=network.target

[Service]
User=osos
WorkingDirectory=/opt/osos
ExecStart=/home/osos/venv/bin/uvicorn main:app --host 0.0.0.0 --port 8000
Restart=always
Environment=PYTHONUNBUFFERED=1

[Install]
WantedBy=multi-user.target
EOF

# 8. Dienst aktivieren
echo "🔁 Starte und aktiviere osos.service..."
sudo systemctl daemon-reexec
sudo systemctl daemon-reload
sudo systemctl enable osos.service

echo "✅ Setup abgeschlossen! Du kannst nun deinen Code nach /opt/osos pushen und den Dienst starten mit:"
echo "   sudo systemctl start osos.service"
echo "👉 Web-API läuft dann unter http://<deine-ip>:8000"

```

---

### 📌 Nutzung

1. Speichern als `setup-osos.sh`
2. Ausführbar machen:
```bash
chmod +x setup-osos.sh
```
3. Skript ausführen:
```bash
./setup-osos.sh
```

---

### 📦 Nächste Schritte nach dem Skript

- OSOS-Code in `/opt/osos` kopieren
- Konfigurationsdatei unter `/etc/osos/config.yaml` bereitstellen
- Dienst starten:
  ```bash
  sudo systemctl start osos.service
  ```
- Testen:  
  `curl http://localhost:8000/`

---
