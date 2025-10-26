
# Section 5 – Functional Verification & Troubleshooting

This section ensures that all three tiers (Web → App → DB) are connected and functioning correctly.  
We will run end-to-end tests and go through common troubleshooting steps.

---

## 5.1 End-to-End Functional Test

From **any system** that can access the Web VM’s IP (`10.10.10.10`):

### Step 1 – Health Check
```bash
curl -s http://10.10.10.10/health
# Expected Output:
# {"status": "ok"}
````

---

### Step 2 – Insert Data via Web Tier

```bash
curl -s -X POST http://10.10.10.10/items \
     -H 'Content-Type: application/json' \
     -d '{"name":"end-to-end-test"}'
# Expected Output:
# {"id": <number>, "name": "end-to-end-test"}
```

---

### Step 3 – Retrieve Data

```bash
curl -s http://10.10.10.10/items
# Expected Output: JSON array containing "end-to-end-test" entry
```

---

### Step 4 – Verify in Database Directly

On the **DB VM**:

```bash
sudo -u postgres psql -d appdb -c "TABLE items;"
# Expected: A row with name 'end-to-end-test'
```

---

## 5.2 Testing Each Tier Individually

**Database Tier**

```bash
# On DB VM
sudo -u postgres psql -d appdb -c "\dt"
```

**Application Tier**

```bash
# On App VM
curl -s http://localhost:8000/health
curl -s -X POST http://localhost:8000/items \
     -H 'Content-Type: application/json' \
     -d '{"name":"direct-app-test"}'
curl -s http://localhost:8000/items
```

**Web Tier**

```bash
# On Web VM
curl -s http://localhost/health
curl -s http://localhost/items
```

---

## 5.3 Common Issues & Fixes

| Symptom                                           | Likely Cause                               | Fix                                                                                                                                  |
| ------------------------------------------------- | ------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------ |
| **`curl` to Web VM returns `502 Bad Gateway`**    | Nginx cannot reach App VM                  | Check `proxy_pass` IP/hostname, test connectivity with `curl http://app.example.local:8000` from Web VM, verify `firewalld` rules.   |
| **`curl` to App VM works but DB operations fail** | DB connection blocked or wrong credentials | Check `/var/lib/pgsql/data/pg_hba.conf` on DB VM, confirm DB user/password in App service file, verify DB firewall allows App VM IP. |
| **`curl` to DB from App VM fails**                | Firewall or SELinux restrictions           | On DB VM: `firewall-cmd --list-all`, allow only App VM’s IP, keep SELinux enforcing (no changes needed for default PostgreSQL).      |
| **Nginx unable to connect due to SELinux**        | `httpd_can_network_connect` not set        | Run: `setsebool -P httpd_can_network_connect 1` on Web VM.                                                                           |
| **Changes to Python app not reflected**           | Gunicorn still running old code            | `systemctl restart appsvc` on App VM after code changes.                                                                             |
| **Service not starting after config changes**     | Syntax or permissions issue                | Check logs with `journalctl -u <service-name> -f`, fix file ownership with `chown appsvc:appsvc /opt/app -R`.                        |

---

## 5.4 Useful Commands for Debugging

**Check open ports**

```bash
ss -tuln
```

**Follow service logs**

```bash
journalctl -u nginx -f
journalctl -u appsvc -f
journalctl -u postgresql -f
```

**Test from inside another tier**

```bash
# From Web VM → App VM
curl http://app.example.local:8000/health

# From App VM → DB VM
psql -U appuser -d appdb -h db.example.local -c "\dt"
```

---

## 5.5 Security Reminder

* Keep **firewalld** rules restrictive:

  * Web VM: only allow HTTP/HTTPS.
  * App VM: only allow from Web VM.
  * DB VM: only allow from App VM.
* Use strong passwords for DB users.
* Use HTTPS in production.
* Keep SELinux **enforcing**.

---

✅ **At this point, your 3-tier application is fully functional and verified!**
You can now extend it by:

* Adding authentication to the API
* Deploying HTTPS with Let’s Encrypt
* Adding a front-end HTML page served by Nginx

