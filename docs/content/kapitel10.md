# Kapitel 10 – Deployment, Logs & Web-Dashboards

<div class="kurs-progress">
  <div class="step done"></div>
  <div class="step done"></div>
  <div class="step done"></div>
  <div class="step done"></div>
  <div class="step done"></div>
  <div class="step done"></div>
  <div class="step done"></div>
  <div class="step done"></div>
  <div class="step done"></div>
  <div class="step active"></div>
</div>

<div class="lernziele" markdown>
<h3>Was du in diesem Kapitel lernst</h3>

- Wie du die **Beispiel-Webapp** mit **SCP, rsync oder Git** auf der Labor-VM deployst
- Wie du eine **Deployment-Checkliste** systematisch abarbeitest und dokumentierst
- Wie du **Logs** liest, Fehler eingrenzt und typische Meldungen interpretierst
- Wie du **Konnektivität** auf allen Ebenen (Host, VM, DB, Browser) verifizierst
- Wie **Plesk**, **CloudPanel** und **manuelle Konfiguration** im Detail verglichen werden
- Wie du das **Modul M5.3a** reflektierst und dein Gesamtsystem dokumentierst
</div>

---

## So gehst du vor

1. Wähle eine **Deploy-Methode** (rsync empfohlen für wiederholtes Deployen).
2. Führe die **Deployment-Checkliste** vollständig durch und halte Screenshots/Logs fest.
3. Simuliere mindestens **einen Fehler** und löse ihn anhand der Logs.
4. Erstelle die **Vergleichsmatrix** Plesk / CloudPanel / Manuell.
5. Bearbeite **Kurzübungen** und den abschließenden **Workshop**.

!!! info "Hinweis für Dozierende"
    Planen Sie **2–3 Unterrichtseinheiten**: (1) Live-Deploy mit rsync + Checkliste, (2) Log-Analyse-Workshop (absichtlich falsche `.env` oder DB-Rechte), (3) Dashboard-Vergleich als Gruppenarbeit. Das Modul endet hier – nutzen Sie den Workshop für eine kurze Reflexion über DevOps-Grundlagen und Berufsfeld Systemintegration.

---

## 10.1 Deployment – Strategien und Methoden

**Deployment** bedeutet: Anwendungscode und Konfiguration von der Entwicklungsumgebung (XAMPP) auf die **Produktions-VM** bringen und dort betriebsbereit machen.

```mermaid
flowchart LR
    DEV([XAMPP lokal\nKapitel 2]) --> GIT([Git Repository\nohne Secrets])
    GIT --> DEP{Deploy-Methode}
    DEP --> SCP[SCP\nEinmalig]
    DEP --> RSYNC[rsync\nWiederholt]
    DEP --> GITPULL[git pull\nauf VM]
    RSYNC --> VM([Linux Lab-VM])
    SCP --> VM
    GITPULL --> VM
    VM --> CHK([Checkliste\nKapitel 10.2])
```

### Grundprinzipien vor jedem Deploy

| Regel | Begründung |
|---|---|
| **Keine Secrets in Git** | `.env`, Passwörter, Private Keys gehören nur auf den Server |
| **Gleiche Projektstruktur** | `public/` als DocumentRoot – lokal und auf der VM identisch |
| **Prod-Config separat** | `APP_ENV=prod`, `display_errors=Off` |
| **Rechte korrekt setzen** | Owner `www-data`, keine world-writable Dateien |
| **Rollback planen** | Vor Deploy: Backup oder Git-Tag setzen |

---

## 10.2 SCP – Einfache Einmal-Übertragung

**SCP** (Secure Copy) kopiert Dateien über SSH – ideal für den **ersten Deploy** oder kleine Projekte.

### Vom Windows-Host (PowerShell / Git Bash)

```bash
# Gesamtes Projekt rekursiv kopieren
scp -r ./webapp/ benutzer@10.0.0.10:/tmp/webapp-deploy/

# Auf der VM: an Zielort verschieben
ssh benutzer@10.0.0.10
sudo rsync -a /tmp/webapp-deploy/ /var/www/webapp/
sudo chown -R www-data:www-data /var/www/webapp
```

### Einzelne Datei aktualisieren

```bash
scp ./webapp/public/index.php benutzer@10.0.0.10:/var/www/webapp/public/
```

| Vorteil | Nachteil |
|---|---|
| Einfach, kein Extra-Tool | Überträgt **immer alles** – langsam bei großen Projekten |
| Funktioniert überall mit SSH | Kein automatischer Ausschluss von `.git/`, `node_modules/` |
| Gut für Einsteiger | Kein Delta – nur Vollkopie |

!!! warning "SCP und versteckte Dateien"
    Unter Windows achte darauf, dass `.env.example` und `.gitignore` mitkopiert werden – aber **niemals** eine lokale `.env` mit echten Prod-Passwörtern hochladen, wenn sie von der VM abweicht.

---

## 10.3 rsync – Empfohlen für wiederholtes Deployen

**rsync** überträgt nur **geänderte** Dateien (Delta-Sync) und kann Verzeichnisse ausschließen.

### Deploy vom Host

```bash
rsync -avz --delete \
  --exclude '.git' \
  --exclude '.env' \
  --exclude 'node_modules' \
  --exclude '.idea' \
  ./webapp/ benutzer@10.0.0.10:/var/www/webapp/
```

| Option | Bedeutung |
|---|---|
| `-a` | Archiv-Modus (Rechte, Zeiten, rekursiv) |
| `-v` | Verbose – zeigt übertragene Dateien |
| `-z` | Kompression während Übertragung |
| `--delete` | Dateien auf Ziel löschen, die lokal nicht mehr existieren |
| `--exclude` | Muster ausschließen |

### Nach rsync auf der VM

```bash
ssh benutzer@10.0.0.10

# Rechte setzen
sudo chown -R www-data:www-data /var/www/webapp
sudo find /var/www/webapp -type d -exec chmod 755 {} \;
sudo find /var/www/webapp -type f -exec chmod 644 {} \;

# .env manuell prüfen (wird nicht per rsync überschrieben)
ls -la /var/www/webapp/.env
```

### Deploy-Skript (optional)

Datei `deploy.sh` im Projektroot:

```bash
#!/bin/bash
set -e
VM="benutzer@10.0.0.10"
TARGET="/var/www/webapp/"

rsync -avz --delete \
  --exclude '.git' --exclude '.env' --exclude 'node_modules' \
  ./ benutzer@10.0.0.10:${TARGET}

ssh ${VM} "sudo chown -R www-data:www-data ${TARGET} && sudo systemctl reload apache2"
echo "Deploy abgeschlossen."
```

---

## 10.4 Git-basiertes Deployment

Alternativ liegt das Projekt in einem **Git-Repository**; die VM holt Updates per `git pull`.

### Einmalige Einrichtung auf der VM

```bash
sudo mkdir -p /var/www
sudo chown benutzer:benutzer /var/www
cd /var/www
git clone https://github.com/dein-user/webapp.git webapp
cd webapp
cp .env.example .env
nano .env   # Prod-Werte eintragen
```

### Updates deployen

```bash
ssh benutzer@10.0.0.10
cd /var/www/webapp
git pull origin main
sudo chown -R www-data:www-data /var/www/webapp
sudo systemctl reload apache2
```

| Vorteil | Nachteil |
|---|---|
| Versionierung auf dem Server nachvollziehbar | `.env` muss separat gepflegt werden |
| Rollback via `git checkout` | Git auf Prod-VM = Angriffsfläche wenn kompromittiert |
| Team-Workflow natürlich | Branch-Management nötig |

!!! tip "Production vs. Development Branch"
    Im Berufsfeld oft: `main` → Prod, Feature-Branches → Staging. Im FIAE-Lab reicht meist ein Branch – dokumentiere trotzdem, welcher Stand deployed ist (`git log -1`).

---

## 10.5 Deployment-Checkliste (vollständig)

Arbeite diese Checkliste **in Reihenfolge** ab und dokumentiere jeden Schritt (Screenshot oder Terminal-Ausgabe).

### Phase 1 – Vorbereitung (lokal)

| Nr. | Schritt | Prüfung | Erledigt |
|---|---|---|---|
| 1.1 | Code lokal getestet | Login, CRUD, alle Rollen | ☐ |
| 1.2 | Keine Debug-Ausgaben | Kein `var_dump`, kein `phpinfo()` | ☐ |
| 1.3 | `.gitignore` korrekt | `.env` ausgeschlossen | ☐ |
| 1.4 | SQL-Schema aktuell | `schema.sql` entspricht DB | ☐ |
| 1.5 | Git-Stand committed | `git status` clean | ☐ |

### Phase 2 – Übertragung

| Nr. | Schritt | Prüfung | Erledigt |
|---|---|---|---|
| 2.1 | Dateien übertragen | rsync/scp/git ohne Fehler | ☐ |
| 2.2 | Projektstruktur vollständig | `public/`, `src/`, `templates/`, `config/` | ☐ |
| 2.3 | Keine Windows-Pfade | Kein `\` in Config-Dateien | ☐ |
| 2.4 | Rechte gesetzt | Owner `www-data:www-data` | ☐ |

### Phase 3 – Konfiguration (VM)

| Nr. | Schritt | Prüfung | Erledigt |
|---|---|---|---|
| 3.1 | `.env` vorhanden | `APP_ENV=prod`, `DB_PASS` gesetzt | ☐ |
| 3.2 | Virtual Host aktiv | `webapp.lab.local` → DocumentRoot `public/` | ☐ |
| 3.3 | PHP-Einstellungen Prod | `display_errors=Off`, `log_errors=On` | ☐ |
| 3.4 | DB erreichbar | `mysql -u webapp_user -p webapp -e "SELECT 1"` | ☐ |
| 3.5 | Tabellen vorhanden | `SHOW TABLES;` → users, articles | ☐ |

### Phase 4 – Netzwerk & Sicherheit

| Nr. | Schritt | Prüfung | Erledigt |
|---|---|---|---|
| 4.1 | UFW aktiv | Port 22, 80, 443 erlaubt | ☐ |
| 4.2 | TLS aktiv | HTTPS ohne Fehler (oder Lab-Warnung dokumentiert) | ☐ |
| 4.3 | HTTP-Redirect | `curl -I http://...` → 301 HTTPS | ☐ |
| 4.4 | `.env` nicht öffentlich | `curl https://.../.env` → 403/404 | ☐ |

### Phase 5 – Funktionstest

| Nr. | Schritt | Prüfung | Erledigt |
|---|---|---|---|
| 5.1 | Startseite | HTTP 200 | ☐ |
| 5.2 | Admin-Login | Erfolgreich mit Test-User | ☐ |
| 5.3 | CRUD Artikel | Create, Read, Update, Delete | ☐ |
| 5.4 | RBAC | viewer/editor/admin korrekt eingeschränkt | ☐ |
| 5.5 | CSRF | Formular ohne Token → 403 | ☐ |
| 5.6 | Logs sauber | Keine PHP-Warnings im Error-Log | ☐ |

### Phase 6 – Dokumentation

| Nr. | Schritt | Erledigt |
|---|---|---|
| 6.1 | Deploy-Datum und Methode notiert | ☐ |
| 6.2 | Git-Commit-Hash auf Prod notiert | ☐ |
| 6.3 | Bekannte Einschränkungen dokumentiert | ☐ |

---

## 10.6 Logs analysieren – systematisch vorgehen

Logs sind das **Flugzeug-Schwarze-Box** deines Servers. Wenn etwas nicht funktioniert, liest du Logs – nicht blind Configs ändern.

### Log-Übersicht

| Log | Pfad (Apache) | Pfad (NGINX) | Inhalt |
|---|---|---|---|
| Access | `/var/log/apache2/*-access.log` | `/var/log/nginx/*-access.log` | Jede HTTP-Anfrage |
| Error | `/var/log/apache2/*-error.log` | `/var/log/nginx/*-error.log` | Server-, PHP-, Proxy-Fehler |
| PHP-FPM | `/var/log/php8.3-fpm.log` | (gleich) | Pool-Start, Worker-Crashes |
| PHP App | `error_log` in php.ini oder App | – | `error_log()` aus PHP |
| MariaDB | `/var/log/mysql/error.log` | – | DB-Start, Query-Fehler |
| systemd | `journalctl -u apache2` | `journalctl -u nginx` | Dienst Start/Stop/Crash |
| Let's Encrypt | `/var/log/letsencrypt/letsencrypt.log` | – | Zertifikats-Anfragen |
| UFW | `/var/log/ufw.log` | – | Blockierte Pakete |

### Fehlersuche – Entscheidungsbaum

```mermaid
flowchart TB
    B([Problem im Browser\n500 / leere Seite / Timeout]) --> A{Erreichbar?}
    A -->|Nein| N[Netzwerk: UFW, DNS, hosts]
    A -->|Ja| C{HTTP-Status?}
    C -->|502/504| FPM[PHP-FPM Log\njournalctl]
    C -->|403| PERM[Dateirechte, RBAC, .htaccess]
    C -->|500| ERR[Webserver Error-Log]
    ERR --> PHP[PHP-Fehler im Error-Log]
    PHP --> DB[MariaDB error.log]
    C -->|200 aber falsch| APP[App-Logik, Session, .env]
```

### Nützliche Befehle

```bash
# Letzte 50 Zeilen Error-Log live verfolgen
sudo tail -f /var/log/apache2/webapp-error.log

# HTTP 500 im Access-Log finden
sudo grep " 500 " /var/log/apache2/webapp-access.log

# Fehler der letzten Stunde (systemd)
sudo journalctl -u apache2 --since "1 hour ago" --no-pager

# Häufigste 404-URLs
sudo awk '{print $7}' /var/log/apache2/webapp-access.log | sort | uniq -c | sort -rn | head -20
```

---

## 10.7 Log-Beispiele und Interpretation

### Beispiel 1 – Falsches DB-Passwort

**Browser:** „Datenbankfehler" oder HTTP 500.

**Apache Error-Log:**

```
[php:error] PHP Fatal error: Uncaught PDOException: SQLSTATE[HY000] [1045]
Access denied for user 'webapp_user'@'localhost' (using password: YES)
in /var/www/webapp/public/index.php:12
```

**Diagnose:** `.env` auf der VM hat falsches `DB_PASS` oder User existiert nicht.

**Lösung:**

```bash
nano /var/www/webapp/.env          # Passwort prüfen
mysql -u webapp_user -p webapp -e "SELECT 1"   # Verbindung testen
```

---

### Beispiel 2 – DocumentRoot zeigt auf falsches Verzeichnis

**Browser:** 403 Forbidden oder Verzeichnislisting ohne CSS.

**Apache Error-Log:**

```
[authz_core:error] AH01630: client denied by server configuration: /var/www/webapp/templates/
```

**Diagnose:** Aufruf trifft `templates/` statt `public/` – Virtual Host DocumentRoot falsch.

**Lösung:** In `/etc/apache2/sites-available/webapp.conf`:

```apache
DocumentRoot /var/www/webapp/public
```

Dann `sudo systemctl reload apache2`.

---

### Beispiel 3 – PHP-FPM Socket nicht erreichbar (NGINX)

**Browser:** 502 Bad Gateway.

**NGINX Error-Log:**

```
connect() to unix:/run/php/php8.3-fpm.sock failed (2: No such file or directory)
```

**Diagnose:** PHP-FPM nicht gestartet oder falscher Socket-Pfad.

**Lösung:**

```bash
sudo systemctl status php8.3-fpm
ls /run/php/
# Pfad in nginx site config anpassen
sudo nginx -t && sudo systemctl reload nginx
```

---

### Beispiel 4 – Permission denied

**Apache Error-Log:**

```
(13)Permission denied: access to /var/www/webapp/public/index.php denied
```

**Lösung:**

```bash
sudo chown -R www-data:www-data /var/www/webapp
sudo find /var/www/webapp -type d -exec chmod 755 {} \;
sudo find /var/www/webapp -type f -exec chmod 644 {} \;
```

---

### Beispiel 5 – CSRF oder Session-Problem

**Browser:** „CSRF-Token ungültig" oder Redirect-Schleife zum Login.

**Kein Eintrag im Error-Log** – App-Logik.

| Symptom | Ursache | Prüfung |
|---|---|---|
| CSRF 403 | Session abgelaufen, Token fehlt im Formular | Session-Cookie gesetzt? `Csrf::field()` im Template? |
| Login-Loop | `session.save_path` nicht beschreibbar | `ls -la /var/lib/php/sessions` |
| HTTPS-Mixed | Cookie `secure` aber HTTP aufgerufen | Nur HTTPS für Admin nutzen |

---

## 10.8 Konnektivität verifizieren

Teste **jede Schicht** einzeln – so findest du schnell, wo die Kette bricht.

### Schicht 1 – Host → VM (Netzwerk)

| Test | Befehl | Erwartung |
|---|---|---|
| Ping | `ping -c 3 10.0.0.10` | Antworten, 0% Loss |
| SSH | `ssh benutzer@10.0.0.10` | Login-Shell |
| Port 80 offen | `curl -I http://10.0.0.10` | HTTP-Header (200/301/403) |
| Port 443 offen | `curl -Ik https://10.0.0.10` | TLS-Handshake (ggf. `-k` im Lab) |

### Schicht 2 – DNS / Hostname

| Test | Befehl | Erwartung |
|---|---|---|
| hosts-Eintrag | `ping webapp.lab.local` | Antwort von 10.0.0.10 |
| HTTP mit Hostname | `curl -I http://webapp.lab.local` | Richtiger Virtual Host (nicht Default) |
| HTTPS | `curl -I https://webapp.lab.local` | 200, gültiges oder Lab-Zertifikat |

### Schicht 3 – VM intern (Dienste)

```bash
# Webserver läuft
sudo systemctl status apache2
# oder: nginx

# PHP-FPM (bei NGINX)
sudo systemctl status php8.3-fpm

# MariaDB
sudo systemctl status mariadb
mysql -u webapp_user -p webapp -e "SELECT COUNT(*) FROM users;"
```

### Schicht 4 – VM → Internet (optional)

```bash
ping -c 3 8.8.8.8
curl -I https://google.com
```

Relevant für: `apt update`, Let's Encrypt Renewal, externe APIs.

### Schicht 5 – Browser-Endtest

| Test | Aktion | Erwartung |
|---|---|---|
| Startseite | `https://webapp.lab.local` | Seite lädt, kein Mixed Content |
| Login | Admin-User | Dashboard sichtbar |
| CRUD | Artikel anlegen | In DB und Liste sichtbar |
| RBAC | Als viewer einloggen | Kein „Benutzer"-Menü, kein Löschen |
| Logout | Session beendet | Redirect zu Login |

### Diagnose-Tools auf der VM

```bash
# Offene Ports
sudo ss -tlnp | grep -E ':80|:443|:3306'

# UFW-Status
sudo ufw status verbose

# Apache VHost testen
apache2ctl -S

# NGINX Config testen
sudo nginx -t
```

---

## 10.9 Web-Dashboards – Plesk vs. CloudPanel vs. Manuell

In diesem Modul hast du **manuell** konfiguriert: Apache/NGINX, PHP, MariaDB, UFW, TLS, Virtual Hosts. In der Praxis setzen viele Hosting-Anbieter auf **Web-Dashboards** – grafische Oberflächen zur Server-Verwaltung.

### Detaillierte Vergleichsmatrix

| Kriterium | Manuell (CLI/Config) | Plesk | CloudPanel |
|---|---|---|---|
| **Lizenz** | Kostenlos (Open Source Stack) | Kommerziell (Plesk Obsidian); Web Admin Edition limitiert | Open Source (AGPL) |
| **Kosten (typisch)** | Nur VM/Infrastruktur | Ab ~€10–50+/Monat je Edition | Kostenlos + VM |
| **Zielgruppe** | Admins, DevOps, Lernende | Hosting-Provider, Agenturen, Enterprise | Self-Hosting, KMU, Einzel-VM |
| **Installationsaufwand** | Hoch (jedes Paket einzeln) | Mittel (Installer) | Niedrig (Script) |
| **Domain anlegen** | Virtual Host / Server Block editieren | GUI: Domain → DocumentRoot | GUI: Site → Domain |
| **SSL/TLS** | Certbot CLI oder manuell | Let's Encrypt Wizard, Auto-Renewal GUI | Let's Encrypt integriert |
| **PHP-Version wählen** | `apt install php8.x`, FPM-Pool | GUI pro Domain | GUI pro Site |
| **Datenbank** | `mysql` CLI, SQL-Dateien | phpMyAdmin / Adminer in GUI | MySQL-User per GUI |
| **Firewall** | UFW / iptables CLI | Plesk Firewall Extension | UFW über Panel |
| **Backups** | Manuell (rsync, mysqldump) | Plesk Backup Manager | Eingeschränkt / manuell |
| **Multi-Tenant** | Eigene Konfiguration nötig | Kernfunktion (Reseller) | Mehrere Sites, weniger Reseller |
| **Lernwert** | **Sehr hoch** – volles Verständnis | Mittel – Abhängigkeit von GUI | Mittel |
| **Fehlersuche** | Logs + Config (volle Kontrolle) | Panel-Logs + Server-Logs | Panel + CLI |
| **Vendor Lock-in** | Keiner | Mittel–hoch | Gering |
| **Ressourcenverbrauch** | Minimal | Hoch (Panel-Dienste) | Moderat |
| **Single-VM-Lab** | **Ideal** für FIAE | Overkill | Gut geeignet |
| **Produktions-Hosting** | Standard bei Cloud/DevOps | Typisch Shared/Managed Hosting | Typisch VPS Self-Hosted |
| **Automatisierung (CI/CD)** | Sehr gut (Ansible, Scripts) | API vorhanden, weniger verbreitet | API begrenzt |
| **Sicherheitsupdates** | Eigene Verantwortung | Panel + OS | Panel + OS |

### Wann welche Variante?

| Situation | Empfehlung | Begründung |
|---|---|---|
| Ausbildung / Verständnis | **Manuell** | Jede Schicht sichtbar, Prüfungsrelevant |
| 50+ Kunden-Domains auf einem Server | **Plesk** | Multi-Tenant, Billing, Support-Tools |
| Eine VPS für eigene Projekte | **CloudPanel** oder manuell | Schneller Einstieg, geringe Kosten |
| Container/Kubernetes-Umgebung | **Manuell / IaC** | Panels passen selten in K8s-Workflow |
| Schnelles Demo-Lab mit GUI | **CloudPanel** | In Minuten einsatzbereit |

### Exemplarische Dashboard-Aufgaben

Falls du Plesk oder CloudPanel in einer **optionalen Übung** installierst:

1. **Domain anlegen** – DocumentRoot auf `/var/www/webapp/public` setzen
2. **SSL aktivieren** – Let's Encrypt per Klick, Redirect HTTP→HTTPS
3. **DB-User erstellen** – Datenbank `webapp`, User mit minimalen Rechten
4. **PHP-Version** – 8.3 wählen, `display_errors` für Prod deaktivieren
5. **Vergleich dokumentieren** – gleiche Aufgabe manuell vs. GUI: Schritte, Dauer, Fehleranfälligkeit

!!! tip "Evaluation dokumentieren"
    Erstelle eine **Kurzmatrix** (max. 1 Seite): Wann würdest du manuell konfigurieren, wann Plesk, wann CloudPanel? Begründe mit **Systemanforderungen**, **Team-Kenntnissen**, **Budget** und **Einsatzzweck**. Diese Reflexion ist prüfungsrelevant.

---

## 10.10 Modulabschluss – Gesamtarchitektur

Du hast in zehn Kapiteln den vollständigen Weg eines Web-Server-Administrators nachgebaut:

```mermaid
flowchart TB
    subgraph Host["Windows + Hyper-V"]
        NAT[NAT-Switch 10.0.0.0/24]
        XAMPP[XAMPP Dev\nKapitel 2]
    end
    subgraph VM["Linux Lab-VM"]
        UFW[UFW\nKapitel 8]
        WS[Apache/NGINX\nKapitel 4/5/7]
        TLS[TLS / HTTPS\nKapitel 9]
        PHP[PHP + Admin-CRUD\nKapitel 6/9]
        DB[MariaDB\nKapitel 6]
    end
    NAT --> UFW
    UFW --> WS --> TLS --> PHP --> DB
    XAMPP -.->|Entwicklung| WS
    XAMPP -.->|Deploy\nKapitel 10| PHP
```

### Kapitelüberblick – Was du kannst

| Kapitel | Kernkompetenz |
|---|---|
| 1 | Hyper-V, VM, NAT-Netzwerk |
| 2 | XAMPP, lokale Entwicklung, Projektstruktur |
| 3 | Linux-Grundlagen, SSH, Paketverwaltung |
| 4 | Apache installieren und konfigurieren |
| 5 | NGINX als Alternative |
| 6 | MariaDB, PDO, Beispiel-Webapp Schema |
| 7 | Virtual Hosts, Dev/Prod-Trennung |
| 8 | UFW, Basis-Härtung |
| 9 | TLS, Admin-CRUD, Auth, RBAC, CSRF |
| 10 | Deployment, Logs, Betrieb, Dashboard-Vergleich |

### Dev/Prod-Trennung – das Wichtigste auf einen Blick

| Aspekt | Entwicklung (XAMPP) | Produktion (VM) |
|---|---|---|
| URL | `http://localhost:8080` | `https://webapp.lab.local` |
| Fehler | Sichtbar im Browser | Nur in Logs |
| Passwörter | Einfach (lokal) | Stark, in `.env` |
| TLS | Optional | Pflicht (Admin!) |
| Deployment | Direkt speichern | rsync/git + Checkliste |

### Reflexionsfragen für den Workshop

1. Welcher Deploy-Schritt ist am fehleranfälligsten – und wie verhinderst du ihn?
2. Nenne **drei** Log-Dateien, die du bei HTTP 500 zuerst prüfst.
3. Warum ist manuelle Konfiguration in der Ausbildung wertvoll, auch wenn Panels schneller sind?
4. Was würdest du **vor** einem echten Produktions-Go-Live zusätzlich tun? (Backups, Monitoring, Staging, …)

Du hast damit den vollständigen Weg abgedeckt: **lokal entwickeln**, **VM bereitstellen**, **Stack konfigurieren**, **absichern**, **Anwendung deployen** und **Betrieb prüfen**. Glückwunsch zum Abschluss des Moduls M5.3a!

---

## Kurzübungen

{{ task(file="tasks/tag10_01.yaml") }}

{{ task(file="tasks/tag10_02.yaml") }}

{{ task(file="tasks/tag10_03.yaml") }}

---

## Workshop

{{ task(file="tasks/workshop_k10.yaml") }}
