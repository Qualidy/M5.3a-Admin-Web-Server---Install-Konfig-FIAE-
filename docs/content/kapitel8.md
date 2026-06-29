# Kapitel 8 – Grundsicherheit & Firewall (UFW)

<div class="kurs-progress">
  <div class="step done"></div>
  <div class="step done"></div>
  <div class="step done"></div>
  <div class="step done"></div>
  <div class="step done"></div>
  <div class="step done"></div>
  <div class="step done"></div>
  <div class="step active"></div>
  <div class="step"></div>
  <div class="step"></div>
</div>

<div class="lernziele" markdown>
<h3>Was du in diesem Kapitel lernst</h3>

- Wie du **UFW** (Uncomplicated Firewall) konfigurierst und Profile nutzt
- Welche **Basis-Härtung** für einen Web-Server-Labor sinnvoll ist
- Wie du SSH absicherst und unnötige Dienste deaktivierst
- Welche Sicherheitsmaßnahmen vor TLS-Einrichtung (Kapitel 9) stehen sollten
</div>

---

## So gehst du vor

1. Aktiviere UFW mit sinnvollen Regeln **bevor** du Port 80/443 öffnest.
2. Härte SSH und System-Updates ein.
3. Dokumentiere offene Ports.
4. Bearbeite **Kurzübungen** und **Workshop**.

---

## 8.1 UFW – Firewall-Grundlagen

```bash
sudo apt install ufw -y
sudo ufw default deny incoming
sudo ufw default allow outgoing

# SSH zuerst – sonst sperrst du dich aus!
sudo ufw allow OpenSSH

# Webserver-Profile (je nach Installation)
sudo ufw allow 'Apache Full'    # Port 80 + 443
# oder
sudo ufw allow 'Nginx Full'

sudo ufw enable
sudo ufw status verbose
```

| UFW-Profil | Ports | Einsatz |
|---|---|---|
| `OpenSSH` | 22/tcp | Remote-Administration |
| `Apache` / `Nginx` | 80/tcp | HTTP |
| `Apache Full` / `Nginx Full` | 80, 443/tcp | HTTP + HTTPS |

!!! warning "SSH vor enable"
    Immer **SSH-Regel setzen**, bevor du `ufw enable` ausführst – besonders bei Cloud-VMs mit öffentlicher IP.

---

## 8.2 Basis-Härtung

**Checkliste Labor-VM:**

| Maßnahme | Befehl / Aktion |
|---|---|
| System aktualisieren | `sudo apt update && sudo apt upgrade -y` |
| Unnötige Dienste stoppen | `systemctl list-units --type=service` prüfen |
| SSH: Root-Login verbieten | `/etc/ssh/sshd_config`: `PermitRootLogin no` |
| SSH: Passwort-Login optional aus | `PasswordAuthentication no` (wenn Key vorhanden) |
| Fail2ban (optional) | `sudo apt install fail2ban` – Schutz vor Brute-Force |
| Dateirechte DocumentRoot | `www-data` als Owner, keine Schreibrechte für Others |

**SSH-Konfiguration prüfen:**

```bash
sudo sshd -t && sudo systemctl reload sshd
```

---

## 8.3 Webserver-spezifische Sicherheit

| Risiko | Gegenmaßnahme |
|---|---|
| Directory Listing | `Options -Indexes` (Apache) / `autoindex off` (NGINX) |
| Zugriff auf `.env` | Block in VHost/Server Block |
| phpinfo() öffentlich | Datei entfernen oder Zugriff sperren |
| SQL-Injection | Prepared Statements (Kapitel 6) |
| XSS | Output escapen (`htmlspecialchars`) |

**Apache – `.env` blockieren** (in Virtual Host):

```apache
<FilesMatch "^\.">
    Require all denied
</FilesMatch>
```

**NGINX:**

```nginx
location ~ /\. {
    deny all;
}
```

---

## 8.4 Sicherheitsarchitektur im Lab

```mermaid
flowchart TB
    I([Internet]) --> H([Windows-Host\nNAT])
    H --> U([UFW\n22, 80, 443])
    U --> W([Webserver])
    W --> P([PHP])
    P --> D([MariaDB\nnur localhost])
```

Im **NAT-Labor** ist die VM nicht direkt aus dem Internet erreichbar – UFW schützt trotzdem vor Fehlkonfigurationen und bereitet dich auf echte Hosting-Szenarien vor.

---

## Kurzübungen

{{ task(file="tasks/tag8_01.yaml") }}

{{ task(file="tasks/tag8_02.yaml") }}

{{ task(file="tasks/tag8_03.yaml") }}

---

## Workshop

{{ task(file="tasks/workshop_k8.yaml") }}
