
# Section 4 – Web VM (Nginx Reverse Proxy)

This section covers setting up the **Web Tier** on the **Web VM**.  
We will configure Nginx to act as a reverse proxy that forwards requests to the Flask application running on the **App VM**.


## 4.1 Install Nginx

```bash
dnf -y install nginx
````


## 4.2 Configure Nginx to Proxy Requests to the App VM

Create a new configuration file for the app:

```bash
cat > /etc/nginx/conf.d/app.conf <<'NGX'
server {
    listen 80;
    server_name _;

    access_log /var/log/nginx/app_access.log;
    error_log  /var/log/nginx/app_error.log;

    location / {
        proxy_pass         http://app.example.local:8000;
        proxy_set_header   Host $host;
        proxy_set_header   X-Real-IP $remote_addr;
        proxy_set_header   X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header   X-Forwarded-Proto $scheme;
    }
}
NGX
```


## 4.3 Enable SELinux HTTP Network Connections

Since Nginx will connect to another host (App VM), SELinux must allow outbound connections:

```bash
setsebool -P httpd_can_network_connect 1
```


## 4.4 Configure Firewall

Allow HTTP traffic (port 80):

```bash
firewall-cmd --permanent --add-service=http
firewall-cmd --reload
```


## 4.5 Start and Enable Nginx

```bash
systemctl enable --now nginx
```


## 4.6 Test the Setup

From the **Web VM**:

```bash
# Health check via proxy
curl -s http://localhost/health

# Insert an item via proxy
curl -s -X POST http://localhost/items \
     -H 'Content-Type: application/json' \
     -d '{"name":"via-web"}'

# List items via proxy
curl -s http://localhost/items
```

From your **local machine** or any host with access to the Web VM:

```bash
# Health check
curl -s http://10.10.10.10/health

# Insert item
curl -s -X POST http://10.10.10.10/items \
     -H 'Content-Type: application/json' \
     -d '{"name":"end-to-end-test"}'

# List items
curl -s http://10.10.10.10/items
```


## 4.7 Verify in Database

On the **DB VM**:

```bash
sudo -u postgres psql -d appdb -c "TABLE items;"
```

You should see the rows inserted via both the App VM direct calls and Web VM proxy calls.



## 4.8 Notes

* Replace `app.example.local` in the Nginx config with the correct hostname or IP of your App VM if DNS resolution is not configured.
* Keep firewall exposure minimal:

  * **Web VM**: Only HTTP/HTTPS to the public
  * **App VM**: Only accessible from Web VM
  * **DB VM**: Only accessible from App VM


