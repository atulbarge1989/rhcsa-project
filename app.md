
# Section 3 – Application VM (Flask + Gunicorn)

This section covers setting up the **Application Tier** on the **App VM**.  
We will deploy a Python Flask API served by Gunicorn, which will connect to the PostgreSQL database on the DB VM.


## 3.1 Install Required Packages

```bash
# Install Python, development tools, and PostgreSQL client libraries
dnf -y install python3 python3-virtualenv gcc python3-devel postgresql-devel
````


## 3.2 Create Application User and Directory Structure

```bash
# Create a dedicated system user for the app
useradd -r -m -d /opt/app -s /sbin/nologin appsvc

# Create application folder
mkdir -p /opt/app/app
chown -R appsvc: /opt/app
```


## 3.3 Set Up Python Virtual Environment and Install Dependencies

```bash
sudo -u appsvc bash <<'EOF'
cd /opt/app

# Create virtual environment
python3 -m venv venv

# Upgrade pip
./venv/bin/pip install --upgrade pip

# Install Flask, Gunicorn, and PostgreSQL driver
./venv/bin/pip install flask gunicorn psycopg2-binary
EOF
```


## 3.4 Create Flask Application

```bash
sudo -u appsvc bash <<'EOF'
cat > /opt/app/app/app.py <<'PY'
import os
from flask import Flask, request, jsonify
import psycopg2

DB_HOST = os.getenv("DB_HOST", "db.example.local")
DB_NAME = os.getenv("DB_NAME", "appdb")
DB_USER = os.getenv("DB_USER", "appuser")
DB_PASS = os.getenv("DB_PASS", "AppUserStrongP@ss")

def get_conn():
    return psycopg2.connect(
        host=DB_HOST, dbname=DB_NAME, user=DB_USER, password=DB_PASS
    )

app = Flask(__name__)

@app.get("/health")
def health():
    return {"status": "ok"}, 200

@app.get("/items")
def list_items():
    with get_conn() as conn, conn.cursor() as cur:
        cur.execute("SELECT id, name, created_at FROM items ORDER BY id;")
        rows = cur.fetchall()
    return jsonify([{"id": r[0], "name": r[1], "created_at": r[2].isoformat()} for r in rows])

@app.post("/items")
def create_item():
    data = request.get_json(force=True) or {}
    name = data.get("name")
    if not name:
        return {"error": "name required"}, 400
    with get_conn() as conn, conn.cursor() as cur:
        cur.execute("INSERT INTO items (name) VALUES (%s) RETURNING id;", (name,))
        new_id = cur.fetchone()[0]
        conn.commit()
    return {"id": new_id, "name": name}, 201

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=8000)
PY
EOF
```

---

## 3.5 Create Systemd Unit for Gunicorn

```bash
cat > /etc/systemd/system/appsvc.service <<'UNIT'
[Unit]
Description=Flask App (Gunicorn)
After=network.target

[Service]
User=appsvc
Group=appsvc
WorkingDirectory=/opt/app/app
Environment=DB_HOST=db.example.local
Environment=DB_NAME=appdb
Environment=DB_USER=appuser
Environment=DB_PASS=AppUserStrongP@ss
ExecStart=/opt/app/venv/bin/gunicorn --bind 0.0.0.0:8000 --workers 2 app:app
Restart=on-failure

[Install]
WantedBy=multi-user.target
UNIT

# Reload systemd and start service
systemctl daemon-reload
systemctl enable --now appsvc
```

---

## 3.6 Configure Firewall

```bash
firewall-cmd --permanent --add-port=8000/tcp
firewall-cmd --reload
```

---

## 3.7 Verify Application Functionality

### Test Locally on App VM

```bash
# Health check
curl -s http://localhost:8000/health

# Insert a test item
curl -s -X POST http://localhost:8000/items \
     -H 'Content-Type: application/json' \
     -d '{"name":"first-item"}'

# List items
curl -s http://localhost:8000/items
```

---

## 3.8 Notes

* Ensure the DB host and credentials in **systemd unit file** match your database setup.
* Keep the firewall open only as needed; in production, expose App tier only to Web tier.
* Use a secure password for `appuser`.

