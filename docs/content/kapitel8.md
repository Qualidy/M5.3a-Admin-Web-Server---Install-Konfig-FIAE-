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

!!! info "Hinweis für Dozierende"
    Sicherheit ist **schichtweise** (Defense in Depth). Planen Sie **2–3 UE**: (1) UFW-Grundlagen & Reihenfolge (SSH zuerst!), (2) SSH-Härtung & Fail2ban-Demo, (3) Webserver-Härtung & Checkliste. **Warnung vor Live-Aussperrung:** Bei Remote-VMs immer eine zweite Session offen halten oder Hyper-V-Konsole bereithalten. Im NAT-Labor ist UFW trotzdem sinnvoll – es trainiert Produktionsdenken.

---

## 8.1 Sicherheitsmodell im Labor

Auch wenn die VM im **NAT** oft nicht direkt aus dem Internet erreichbar ist, gelten dieselben Prinzipien wie in der Produktion: minimale Angriffsfläche, aktuelle Software, getrennte Rechte.

```mermaid
flowchart TB
    I([Internet]) --> H([Windows-Host\nHyper-V NAT])
    H --> U([UFW\n22, 80, 443])
    U --> W([Webserver\nApache/NGINX])
    W --> P([PHP-FPM])
    P --> D([MariaDB\n127.0.0.1:3306])
    U --> S([SSH\ngehärtet])
```

| Schicht | Maßnahme | Kapitel |
|---|---|---|
| Netzwerk | UFW, nur nötige Ports | 8 |
| Transport | TLS (HTTPS) | 9 |
| Anwendung | Prepared Statements, RBAC | 6, 9 |
| Daten | DB nur localhost, Backups | 6 |
| Betrieb | Updates, Monitoring, Logs | 8, 10 |

---

## 8.2 UFW – Uncomplicated Firewall

**UFW** ist ein benutzerfreundliches Frontend für **iptables/nftables** unter Ubuntu. Es verwaltet eingehende und ausgehende Regeln mit einer einfachen Syntax.

### Installation und Grundkonfiguration

```bash
sudo apt install ufw -y
sudo ufw default deny incoming
sudo ufw default allow outgoing
```

| Default-Policy | Bedeutung |
|---|---|
| `deny incoming` | Alles Eingehende blockieren – außer explizit erlaubte Regeln |
| `allow outgoing` | Ausgehende Verbindungen (Updates, DNS, apt) erlauben |

### Regeln setzen – Reihenfolge ist kritisch!

```bash
# 1. SSH ZUERST – sonst sperrst du dich aus!
sudo ufw allow OpenSSH

# 2. Webserver (je nach Installation genau EINES):
sudo ufw allow 'Apache Full'    # Port 80 + 443
# oder
sudo ufw allow 'Nginx Full'

# 3. Firewall aktivieren
sudo ufw enable

# 4. Status prüfen
sudo ufw status verbose
sudo ufw status numbered
```

!!! warning "SSH vor enable"
    Immer **SSH-Regel setzen**, bevor du `ufw enable` ausführst – besonders bei Cloud-VMs mit öffentlicher IP. Im Labor: Recovery über die **Hyper-V-VM-Konsole** (virtuelle Tastatur), falls SSH blockiert ist.

### UFW-Anwendungsprofile

| UFW-Profil | Ports | Einsatz |
|---|---|---|
| `OpenSSH` | 22/tcp | Remote-Administration |
| `Apache` | 80/tcp | HTTP only |
| `Apache Full` | 80, 443/tcp | HTTP + HTTPS |
| `Nginx` | 80/tcp | HTTP only |
| `Nginx Full` | 80, 443/tcp | HTTP + HTTPS |

Profile anzeigen:

```bash
sudo ufw app list
sudo ufw app info 'Apache Full'
```

### Manuelle Port-Regeln

```bash
sudo ufw allow 80/tcp comment 'HTTP Web'
sudo ufw allow 443/tcp comment 'HTTPS Web'
sudo ufw allow from 10.0.0.0/24 to any port 22 proto tcp comment 'SSH nur aus Lab-Netz'
```

### Regeln verwalten

```bash
sudo ufw status numbered
# Beispiel-Ausgabe:
# [ 1] 22/tcp    ALLOW IN    Anywhere
# [ 2] 80,443/tcp ALLOW IN    Anywhere

sudo ufw delete 2              # nach Nummer löschen
sudo ufw disable               # Firewall temporär aus (nur Debug!)
sudo ufw reset                 # alle Regeln zurücksetzen – Vorsicht!
```

### Logging

```bash
sudo ufw logging on
sudo tail -f /var/log/ufw.log
```

| Log-Level | Einsatz |
|---|---|
| `off` | Kein UFW-Log |
| `low` | Blockierte Pakete |
| `medium` | + erlaubte Pakete (laut) |
| `high` | sehr detailliert |

Für das Labor reicht `low` oder `medium` bei Fehlersuche.

---

## 8.3 Offene Ports dokumentieren und prüfen

Als Admin musst du wissen, **welche Dienste lauschen**:

```bash
sudo ss -tlnp
sudo ss -ulnp
sudo lsof -i -P -n | grep LISTEN
```

### Typische Labor-VM nach Kapitel 1–7

| Port | Dienst | UFW-Regel | Von außen nötig? |
|---|---|---|---|
| 22 | SSH | OpenSSH | ja (Administration) |
| 80 | HTTP | Apache/Nginx Full | ja (Webapp) |
| 443 | HTTPS | Apache/Nginx Full | ja (ab Kap. 9) |
| 3306 | MariaDB | **keine** – blockiert | nein (nur localhost) |
| 25 | SMTP | blockiert | nein |

MariaDB sollte **nicht** in `ss` auf `0.0.0.0:3306` lauschen – nur `127.0.0.1:3306`. Falls doch:

```bash
# In /etc/mysql/mariadb.conf.d/50-server.cnf:
# bind-address = 127.0.0.1
sudo systemctl restart mariadb
```

---

## 8.4 SSH absichern

SSH ist die **Fernwartungs-Tür** zur VM – häufiges Angriffsziel (Brute-Force, Credential Stuffing).

### Konfigurationsdatei bearbeiten

```bash
sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.backup
sudo nano /etc/ssh/sshd_config
```

### Empfohlene Einstellungen (Labor)

| Direktive | Wert | Begründung |
|---|---|---|
| `PermitRootLogin` | `no` | Root nicht direkt per SSH |
| `PasswordAuthentication` | `no` * | Keys statt Passwörter (* wenn Keys eingerichtet) |
| `PubkeyAuthentication` | `yes` | SSH-Key-Login erlauben |
| `MaxAuthTries` | `3` | Weniger Versuche pro Verbindung |
| `X11Forwarding` | `no` | Nicht benötigt auf Server |
| `AllowUsers` | `admin` | Optional: nur bestimmte User |

Beispiel-Ausschnitt:

```
PermitRootLogin no
PubkeyAuthentication yes
PasswordAuthentication no
MaxAuthTries 3
```

### Konfiguration testen und anwenden

```bash
sudo sshd -t                    # Syntax prüfen – MUSS vor reload!
sudo systemctl reload sshd
```

!!! warning "Nicht die aktive Session schließen"
    Teste SSH in einem **zweiten Terminal**, bevor du die erste Session beendest. Bei Fehlkonfiguration: Recovery über VM-Konsole und Backup-Config `sshd_config.backup`.

### SSH-Key-Authentifizierung (Kurzüberblick)

Public Key auf der VM in `~/.ssh/authorized_keys` eintragen (`chmod 600`). Auf Windows: `ssh-keygen -t ed25519`, dann Key per `ssh-copy-id` oder manuell kopieren.

---

## 8.5 Fail2ban – Schutz vor Brute-Force

**Fail2ban** überwacht Logdateien (z. B. `/var/log/auth.log`) und **blockiert IP-Adressen** temporär, wenn zu viele Fehlversuche erkannt werden.

### Installation und Basisstart

```bash
sudo apt install fail2ban -y
sudo systemctl enable --now fail2ban
sudo fail2ban-client status
```

### Standard-Jail für SSH

Ubuntu bringt oft `/etc/fail2ban/jail.d/defaults-debian.conf` mit aktivem `[sshd]` mit.

Status prüfen:

```bash
sudo fail2ban-client status sshd
```

Beispiel-Ausgabe:

```
Status for the jail: sshd
|- Filter: sshd
|  `- Currently failed: 0
|  `- Total failed:     12
`- Actions
   `- Currently banned: 1
   `- Total banned:     3
```

### Fail2ban und UFW

Fail2ban kann UFW-Regeln dynamisch ergänzen (`action = ufw`). Gebannte IPs erscheinen dann in `sudo ufw status`.

!!! info "Hinweis für Dozierende"
    Fail2ban im NAT-Labor ist **didaktisch** wertvoll, aber Angriffe von außen sind selten. Demo: absichtlich 6× falsches SSH-Passwort → `fail2ban-client status sshd` zeigt Ban. Erklären Sie den Unterschied: UFW = statische Regeln, Fail2ban = **reaktive** Blockade.

---

## 8.6 System-Updates und unnötige Dienste

### Pakete aktuell halten

```bash
sudo apt update
sudo apt upgrade -y
sudo apt autoremove -y
```

| Befehl | Wann |
|---|---|
| `apt update` | Paketlisten aktualisieren |
| `apt upgrade` | Installierte Pakete aktualisieren |
| `unattended-upgrades` | Automatische Security-Updates (Prod) |

Automatische Security-Updates (Prod-Referenz): Paket `unattended-upgrades` – im Labor reicht manuelles `apt upgrade`.

### Dienste inventarisieren

```bash
systemctl list-units --type=service --state=running
```

Typische Kandidaten zum Deaktivieren (falls installiert und ungenutzt):

```bash
sudo systemctl disable --now avahi-daemon    # mDNS – auf Server selten nötig
sudo systemctl disable --now cups             # Drucker – auf Web-VM unnötig
```

**Regel:** Was nicht läuft, kann nicht angegriffen werden – aber Dienste nur abschalten, wenn ihr ihre Funktion kennt.

---

## 8.7 Webserver-spezifische Sicherheit

### Risiken und Gegenmaßnahmen

| Risiko | Gegenmaßnahme | Wo |
|---|---|---|
| Directory Listing | `Options -Indexes` / `autoindex off` | VHost / Server Block |
| Zugriff auf `.env` | Block Dotfiles | VHost / NGINX `location` |
| Zugriff auf `.git` | Block versteckte Pfade | wie oben |
| `phpinfo()` öffentlich | Datei löschen oder sperren | DocumentRoot |
| SQL-Injection | Prepared Statements | PHP (Kap. 6) |
| XSS | Output escapen (`htmlspecialchars`) | PHP-Templates |
| Upload von PHP-Shells | Upload-Verzeichnis ohne PHP-Ausführung | VHost |
| Server-Version preisgeben | `ServerTokens Prod`, `server_tokens off` | Apache / NGINX |

### Apache – Dotfiles blockieren

In Virtual Host (Kapitel 7):

```apache
<FilesMatch "^\.">
    Require all denied
</FilesMatch>

# Zusätzlich: phpinfo und Testskripte
<FilesMatch "^(phpinfo|db-test)\.php$">
    Require all denied
</FilesMatch>
```

Global in `/etc/apache2/conf-available/security.conf`:

```apache
ServerTokens Prod
ServerSignature Off
TraceEnable Off
```

```bash
sudo a2enconf security
sudo systemctl reload apache2
```

### NGINX – Dotfiles und sensible Pfade

```nginx
location ~ /\. {
    deny all;
    return 404;
}

location ~* /(uploads|files)/.*\.php$ {
    deny all;
}

server_tokens off;
```

```bash
sudo nginx -t && sudo systemctl reload nginx
```

### Dateirechte DocumentRoot

```bash
sudo chown -R www-data:www-data /var/www/webapp
sudo find /var/www/webapp -type d -exec chmod 755 {} \;
sudo find /var/www/webapp -type f -exec chmod 644 {} \;
sudo chmod 600 /var/www/webapp/.env
```

| Pfad | Owner | Modus | Grund |
|---|---|---|---|
| `public/` | www-data | 755 / 644 | Webserver liest, führt PHP aus |
| `.env` | www-data oder root | **600** | Secrets nur für Owner |
| `config/` | www-data | 640 | Kein World-Read |
| Uploads (ohne PHP) | www-data | 755 | Schreiben durch App |

---

## 8.8 Härtungs-Checkliste – Labor-VM

Nutze diese Checkliste vor Kapitel 9 (TLS) und dokumentiere den Status.

### Netzwerk & Firewall

- [ ] UFW aktiv: `default deny incoming`
- [ ] SSH (22) explizit erlaubt
- [ ] HTTP/HTTPS (80/443) erlaubt
- [ ] MariaDB **nicht** von außen erreichbar (`127.0.0.1` only)
- [ ] Offene Ports dokumentiert (`ss -tlnp`)

### SSH & Zugriff

- [ ] `PermitRootLogin no`
- [ ] SSH-Key-Auth eingerichtet (wenn Passwort-Auth aus)
- [ ] `sshd -t` ohne Fehler
- [ ] Fail2ban aktiv für `sshd` (optional, empfohlen)

### System

- [ ] `apt update && apt upgrade` durchgeführt
- [ ] Unnötige Dienste deaktiviert
- [ ] Zeitzone korrekt (`timedatectl`)

### Webserver & Anwendung

- [ ] DocumentRoot = `public/` only
- [ ] Dotfiles (`.env`, `.git`) blockiert
- [ ] Directory Listing aus
- [ ] `phpinfo()` / `db-test.php` entfernt oder gesperrt
- [ ] `display_errors = Off` in Prod
- [ ] Prepared Statements in PHP (Kap. 6)
- [ ] `.env` chmod 600, nicht in Git

### Datenbank

- [ ] Dedizierter DB-User mit Minimalrechten
- [ ] `mysql_secure_installation` durchgeführt
- [ ] Backup getestet (Kap. 6)

```mermaid
flowchart LR
    subgraph done["Vor TLS (Kap. 9)"]
        A[UFW]
        B[SSH]
        C[Web-Härtung]
        D[DB localhost]
    end
    subgraph next["Kapitel 9"]
        E[HTTPS / Certbot]
        F[CRUD + RBAC]
    end
    A --> E
    B --> E
    C --> F
    D --> F
```

---

## 8.9 Häufige Probleme und Lösungen

| Symptom | Mögliche Ursache | Lösung |
|---|---|---|
| SSH timeout nach `ufw enable` | SSH-Regel fehlt | VM-Konsole: `ufw allow OpenSSH` oder `ufw disable` |
| Webseite nicht erreichbar | Port 80 nicht in UFW | `ufw allow 'Apache Full'` |
| `sshd -t` Fehler | Tippfehler in Config | Backup `sshd_config.backup` zurückspielen |
| Ausgesperrt trotz Key | Falscher User / Rechte | `authorized_keys` chmod 600, Owner prüfen |
| Fail2ban bannt eigene IP | Zu viele Test-Logins | `sudo fail2ban-client set sshd unbanip <IP>` |
| 403 auf legitime Seite | Zu restriktive FilesMatch | Regeln für Dotfiles vs. `.well-known` prüfen |
| Certbot schlägt fehl (Kap. 9) | Port 443 blockiert | UFW: 443 erlauben |
| UFW-Regel wirkt nicht | Falsche Reihenfolge / IPv6 | `ufw status verbose`; ggf. `allow 80/tcp` explizit |
| Nach Härtung PHP leer | `disable_functions` zu streng | Funktionen schrittweise freigeben |

### Recovery-Szenario: Ausgesperrt durch UFW

1. Hyper-V-Manager → VM → **Connect** (virtuelle Konsole)
2. Als lokaler User einloggen
3. `sudo ufw allow OpenSSH` oder `sudo ufw disable`
4. Regeln korrigieren, erneut `ufw enable`

---

## Kurzübungen

{{ task(file="tasks/tag8_01.yaml") }}

{{ task(file="tasks/tag8_02.yaml") }}

{{ task(file="tasks/tag8_03.yaml") }}

---

## Workshop

{{ task(file="tasks/workshop_k8.yaml") }}
