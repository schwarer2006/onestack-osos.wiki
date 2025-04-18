Natürlich! Hier ist eine **ausführliche Erklärung des `setup-osos.sh`-Skripts**, das deinen **Ubuntu-Server** auf die Ausführung von **OSOS – OneStack Object Store** vorbereitet:

---

## 🧠 Ziel des Skripts

Das Skript automatisiert die komplette Einrichtung eines Ubuntu-Servers, damit du OSOS sofort produktionsbereit betreiben kannst. Es richtet:

- das Betriebssystem und benötigte Pakete ein
- einen dedizierten Benutzer `osos`
- alle Ordner und Rechte
- eine Python-Umgebung
- eine systemd-Service-Datei
- eine grundlegende Firewall-Konfiguration

---

## 📜 Schritt-für-Schritt Erklärung

---

### 1️⃣ **System-Update & Basis-Pakete**

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y python3 python3-venv python3-pip git curl ufw nginx
```

- **`python3`, `pip`, `venv`** → Damit OSOS als FastAPI-App laufen kann
- **`git`** → Für Code-Deployments via GitHub/GitLab
- **`curl`** → Für einfache API-Tests
- **`ufw`** → Uncomplicated Firewall, um Zugriffe zu steuern
- **`nginx`** → Optional für HTTPS/Reverse Proxy

---

### 2️⃣ **Benutzer `osos` anlegen**

```bash
sudo useradd -m -s /bin/bash osos
sudo passwd osos
sudo usermod -aG sudo osos
```

- Trennt OSOS vom Root-User
- Ermöglicht sauberen Betrieb unter einem dedizierten Service-Konto

---

### 3️⃣ **Wichtige Verzeichnisse anlegen**

```bash
sudo mkdir -p /opt/osos
sudo mkdir -p /srv/osos-storage
sudo mkdir -p /etc/osos
sudo mkdir -p /var/log/osos
```

| Pfad                   | Funktion                                      |
|------------------------|-----------------------------------------------|
| `/opt/osos`            | Hauptverzeichnis für den OSOS-App-Code       |
| `/srv/osos-storage`    | Speicherort für hochgeladene Dateien         |
| `/etc/osos`            | Konfiguration (`config.yaml` etc.)           |
| `/var/log/osos`        | Logs, z. B. Zugriffe, Fehler, Audit Trails    |

---

### 4️⃣ **Berechtigungen setzen**

```bash
sudo chown -R osos:osos ...
```

- Alle oben genannten Verzeichnisse gehören dem Benutzer `osos`
- Schutz vor unbefugtem Zugriff

---

### 5️⃣ **Firewall einrichten**

```bash
sudo ufw allow OpenSSH
sudo ufw allow 8000
sudo ufw allow 'Nginx Full'
sudo ufw enable
```

- Lässt nur Verbindungen über SSH (Admin), Port 8000 (OSOS API) und Nginx (HTTP/HTTPS) zu
- Blockiert alles andere per Default

---

### 6️⃣ **Python-Umgebung installieren**

```bash
sudo -u osos bash -c "
cd ~
python3 -m venv venv
...
"
```

- Richtet ein virtuelles Python-Environment ein, das isoliert von System-Python läuft
- Installiert benötigte Pakete: `fastapi`, `uvicorn`, `pyyaml`, `multipart` (für Datei-Uploads)

---

### 7️⃣ **Systemd-Dienst konfigurieren**

```bash
sudo tee /etc/systemd/system/osos.service > /dev/null <<EOF
...
EOF
```

- Definiert den **Autostart der OSOS-App** beim Server-Start
- Nutzt `uvicorn`, um FastAPI bereitzustellen (Port 8000)
- Restart automatisch bei Fehlern
- Arbeitet direkt im `/opt/osos`-Verzeichnis

---

### 8️⃣ **Dienst aktivieren**

```bash
sudo systemctl daemon-reload
sudo systemctl enable osos.service
```

- Registriert den Dienst bei `systemd`
- Aktiviert automatischen Start nach Neustart

---

### ✅ Ergebnis

Nach Ausführung:
- Dein Server ist bereit, OSOS zu hosten
- Du kannst deinen OSOS-Code nach `/opt/osos` deployen
- Starte die App per:
  ```bash
  sudo systemctl start osos.service
  ```
- API erreichbar unter:  
  `http://<server-ip>:8000/`

---

## 🧩 Was du danach tun kannst

- **Dein Git-Repo klonen oder Code deployen**
- **`config.yaml` in `/etc/osos` ablegen**
- **`systemctl restart osos.service`** ausführen
- (Optional) **HTTPS-Proxy mit Nginx einrichten**

---