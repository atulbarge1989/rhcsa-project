# 3-Tier Application Deployment – Topology & Common Preparation

This guide describes the topology and initial setup steps for deploying a 3-tier application across three Linux virtual machines (VMs).

---

## Topology

We will set up **three** VMs, each running on RHEL/Rocky/Alma 9 (or similar).  
Each VM will host one tier of the application.

| Tier  | Hostname            | Example IP     | Purpose                              |
|-------|---------------------|----------------|---------------------------------------|
| Web   | `web.example.local` | `10.10.10.10`  | Nginx reverse proxy (frontend)       |
| App   | `app.example.local` | `10.10.10.20`  | Python Flask app (backend API)       |
| DB    | `db.example.local`  | `10.10.10.30`  | PostgreSQL database (data storage)   |

**Key Points:**
- Each VM is on the same private network/subnet.
- Hostnames must resolve to their IP addresses.
- SELinux should remain **enforcing**.
- `firewalld` should be running on all machines.
- Local DNS must be configured for all VMs.

