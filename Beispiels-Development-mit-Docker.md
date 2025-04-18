Perfekt! Hier ist eine **Docker-Compose-Datei** für den Betrieb von **OSOS – OneStack Object Store** inklusive:

- Python-Backend (FastAPI + Uvicorn)
- Mounts für deine Konfigurations- und Speicherpfade
- Möglichkeit, das Ganze später mit Nginx oder Traefik zu erweitern

---

## 📦 `docker-compose.yaml`

```yaml
version: "3.9"

services:
  osos:
    container_name: osos
    build:
      context: .
      dockerfile: Dockerfile
    restart: unless-stopped
    ports:
      - "8000:8000"  # API verfügbar unter http://localhost:8000
    environment:
      - OSOS_ENV=prod
    volumes:
      - ./storage:/app/storage                # Speichert Daten dauerhaft
      - ./config.yaml:/app/config.yaml        # Konfigurationsdatei
      - ./logs:/app/logs                      # Logs
    networks:
      - osos-net

networks:
  osos-net:
    driver: bridge
```

---

## 🐳 Beispiel: `Dockerfile` im selben Verzeichnis

```dockerfile
# Base image
FROM python:3.11-slim

# Set workdir
WORKDIR /app

# Copy source
COPY . .

# Install dependencies
RUN pip install --no-cache-dir -r requirements.txt

# Expose port
EXPOSE 8000

# Start OSOS
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

---

## 📄 Beispiel: `requirements.txt`

```txt
fastapi
uvicorn
pyyaml
python-multipart
```

---

## 📂 Projektstruktur (minimal)

```text
onestack-osos/
├── app/                  # Python-Code (FastAPI Module)
├── config.yaml           # Deine OSOS-Konfiguration
├── Dockerfile
├── docker-compose.yaml
├── requirements.txt
├── main.py
├── storage/              # Persistenter Speicher für Dateien
└── logs/                 # Logs
```

---

## ▶️ Starten

```bash
# Projektverzeichnis aufrufen
cd onestack-osos

# OSOS starten
docker-compose up --build -d
```

Danach ist die API erreichbar unter:  
📍 `http://localhost:8000/`

---

### 🧩 Erweiterbar um:

- ✅ HTTPS via Traefik oder Nginx + Let's Encrypt
- ✅ S3-Kompatibilität (optional)
- ✅ Auth-Keys mit Secrets
- ✅ UI als separater Service
- ✅ PostgreSQL oder DuckDB Container

---