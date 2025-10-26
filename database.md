
# Section 2 – Database VM (PostgreSQL Setup)

This section covers the installation, configuration, and initial database setup on the **Database VM**.

---

## 2.1 Install and Initialize PostgreSQL

```bash
# Install PostgreSQL and additional utilities
dnf -y install postgresql-server postgresql-contrib

# Initialize the database
postgresql-setup --initdb
```


## 2.2 Configure PostgreSQL to Listen for Remote Connections

1. **Edit `postgresql.conf`** to listen on all interfaces:

```bash
sed -i "s/^#listen_addresses.*/listen_addresses = '*'/" /var/lib/pgsql/data/postgresql.conf
```

2. **Edit `pg_hba.conf`** to allow the App VM to connect:

```bash
cat >> /var/lib/pgsql/data/pg_hba.conf <<'EOF'
# Allow the App VM to connect using md5 authentication
host    appdb       appuser     10.10.10.20/32         md5
EOF
```

## 2.3 Start PostgreSQL and Configure Firewall

```bash
# Enable and start PostgreSQL service
systemctl enable --now postgresql

# Allow PostgreSQL service through firewall
firewall-cmd --permanent --add-service=postgresql
firewall-cmd --reload
```

## 2.4 Create Database, User, and Schema

Run the following commands as the `postgres` user:

```bash
sudo -u postgres psql <<'SQL'
#Create a database
CREATE DATABASE appdb;

#Create a dedicated user with a secure password
CREATE USER appuser WITH PASSWORD 'AppUserStrongP@ss';

#Grant privileges on the database
GRANT ALL PRIVILEGES ON DATABASE appdb TO appuser;

#Connect to the new database
\c appdb

#Create a sample table
CREATE TABLE items (
  id SERIAL PRIMARY KEY,
  name TEXT NOT NULL,
  created_at TIMESTAMP DEFAULT now()
);

#Grant table privileges to the app user
GRANT ALL ON TABLE items TO appuser;

#Grant sequence usage rights
GRANT USAGE, SELECT ON SEQUENCE items_id_seq TO appuser;
SQL
```

---

## 2.5 Verify Database Functionality

1. **Check PostgreSQL is listening on port 5432**:

```bash
ss -tuln | grep 5432
```

2. **Test connection locally**:

```bash
psql -U appuser -d appdb -h localhost
```

3. **Test connection from the App VM** (this will be possible after the App VM is set up):

```bash
psql -U appuser -d appdb -h db.example.local
```

## Notes:

* Replace `AppUserStrongP@ss` with a strong, secure password.
* Ensure only the **App VM's IP** is allowed in `pg_hba.conf` for security.
* Keep `SELinux` enforcing; no changes needed for default PostgreSQL setup.


