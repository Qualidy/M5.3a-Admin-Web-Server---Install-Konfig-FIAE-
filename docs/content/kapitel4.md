# Kapitel 4 – Webserver installieren (Apache/NGINX)

<div class="kurs-progress">
  <div class="step done"></div>
  <div class="step done"></div>
  <div class="step done"></div>
  <div class="step active"></div>
  <div class="step"></div>
  <div class="step"></div>
  <div class="step"></div>
  <div class="step"></div>
  <div class="step"></div>
  <div class="step"></div>
</div>

<div class="lernziele" markdown>
<h3>Was du in diesem Kapitel lernst</h3>

- Wie du **Apache** und **NGINX** auf einer Ubuntu-Linux-VM installierst und welche Pakete dafür nötig sind
- Wie du Webserver-Dienste mit **systemd** startest, aktivierst, neu lädst und den Status prüfst
- Wo sich **Konfigurationsdateien**, **Virtual Hosts** und **Server Blocks** befinden und wie die Struktur aufgebaut ist
- Wie **Access-** und **Error-Logs** funktionieren und was du darin liest
- Wie du die Installation mit **curl**, Browser und Testseiten **verifizierst** und typische Fehler behebst
</div>

---

## So gehst du vor

1. Stelle sicher, dass deine Lab-VM (Kapitel 3) per SSH erreichbar ist und `apt update` funktioniert.
2. Wähle **einen** Webserver für dein Labor: **Apache** oder **NGINX** – dokumentiere die Entscheidung.
3. Installiere den Dienst, aktiviere Autostart und prüfe den Status mit `systemctl`.
4. Lege eine **Testseite** an, rufe sie vom Windows-Host auf und lies das **Access-Log**.
5. Dokumentiere alle **Pfade** (Config, DocumentRoot, Logs) für Kapitel 5–10.
6. Bearbeite die **Kurzübungen** und den **Workshop**.

!!! info "Hinweis für Dozierende"
    Dieses Kapitel deckt **beide** Webserver ab – Teilnehmende installieren aber nur **einen**. Empfehlung: 2 UE Theorie (Apache vs. NGINX, systemd, Logs), 1–2 UE Praxis (Installation + Verifikation). Live-Demo: `curl -I` vom Host zeigt Header ohne Browser. Zeigen Sie bewusst einen **Configtest-Fehler** (`apache2ctl configtest` / `nginx -t`) und die Wirkung von `systemctl reload` vs. `restart`. Kapitel 5 schließt direkt an – Webserver-Wahl nicht wechseln ohne Neuinstallation.

---

## 4.1 Webserver-Rolle im Stack – Kurzrekapitulation

Der **Webserver** ist die Schicht, die HTTP-Anfragen auf **Port 80** (HTTP) oder **443** (HTTPS) annimmt. Er mappt URLs auf Dateien im **DocumentRoot**, leitet dynamische Anfragen an PHP weiter (Kapitel 5) und schreibt **Logs**.

```mermaid
flowchart LR
    B([Browser / curl\nauf Host]) -->|HTTP Port 80| W([Webserver\nApache oder NGINX])
    W --> S([Statische Dateien\nHTML, CSS, Bilder])
    W --> P([PHP – Kapitel 5])
    W --> L([Access- / Error-Log])
```

In diesem Kapitel: nur **statische** Antworten – PHP folgt in Kapitel 5.

| Kriterium | Apache | NGINX |
|---|---|---|
| Paket (Ubuntu) | `apache2` | `nginx` |
| systemd-Dienst | `apache2` | `nginx` |
| Config-Hauptpfad | `/etc/apache2/` | `/etc/nginx/` |
| Site-Config | Virtual Hosts | Server Blocks |
| Standard-DocumentRoot | `/var/www/html/` | `/var/www/html/` |
| PHP (typisch) | mod_php (K5) | PHP-FPM (K5) |

---

## 4.2 Apache installieren

### Installation und erster Start

```bash
sudo apt update
sudo apt install apache2 -y
sudo systemctl enable --now apache2
sudo systemctl status apache2
```

**Erwartung bei `status`:** `Active: active (running)` in grün, `enabled` für Autostart.

### Verifizierung vom Windows-Host

```powershell
curl -I http://10.0.0.10
```

Typische Antwort:

```
HTTP/1.1 200 OK
Server: Apache/2.4.xx (Ubuntu)
...
```

Alternativ im Browser: `http://10.0.0.10/` → Ubuntu/Apache-Standardseite „It works".

### Apache-Konfigurationsstruktur

| Pfad | Inhalt |
|---|---|
| `/etc/apache2/apache2.conf` | Hauptkonfiguration, globale Einstellungen |
| `/etc/apache2/sites-available/` | Virtual-Host-Definitionen (alle Sites) |
| `/etc/apache2/sites-enabled/` | Aktive Sites (Symlinks nach `sites-available`) |
| `/etc/apache2/mods-available/` | Module (z. B. `php`, `ssl`, `rewrite`) |
| `/etc/apache2/mods-enabled/` | Aktive Module |
| `/etc/apache2/conf-available/` | Zusatz-Snippets |
| `/etc/apache2/conf-enabled/` | Aktive Snippets |
| `/var/www/html/` | Standard-**DocumentRoot** |
| `/var/log/apache2/access.log` | Jede HTTP-Anfrage (Zeit, IP, URL, Status) |
| `/var/log/apache2/error.log` | Fehler, Warnungen, PHP-Fehler (später) |

```mermaid
flowchart TB
    AC[apache2.conf] --> SA[sites-available/]
    SA --> SE[sites-enabled/\nSymlinks]
    AC --> MA[mods-available/]
    MA --> ME[mods-enabled/]
    SE --> VHOST[000-default.conf\nVirtual Host]
    VHOST --> WWW[/var/www/html/]
```

### Standard Virtual Host (Auszug)

Datei `/etc/apache2/sites-available/000-default.conf`:

```apache
<VirtualHost *:80>
    ServerAdmin webmaster@localhost
    DocumentRoot /var/www/html

    ErrorLog ${APACHE_LOG_DIR}/error.log
    CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>
```

Sites aktivieren/deaktivieren:

```bash
sudo a2ensite 000-default.conf   # Symlink nach sites-enabled
sudo a2dissite 000-default.conf  # entfernen
sudo systemctl reload apache2
```

!!! tip "Apache-Hilfsbefehle"
    `apache2ctl -S` zeigt alle Virtual Hosts und ihre DocumentRoots. `apache2ctl -M` listet geladene Module.

---

## 4.3 NGINX installieren

### Installation und erster Start

```bash
sudo apt update
sudo apt install nginx -y
sudo systemctl enable --now nginx
sudo systemctl status nginx
```

### Verifizierung

```powershell
curl -I http://10.0.0.10
```

Typische Antwort:

```
HTTP/1.1 200 OK
Server: nginx/1.24.x (Ubuntu)
...
```

Browser: `http://10.0.0.10/` → „Welcome to nginx!".

### NGINX-Konfigurationsstruktur

| Pfad | Inhalt |
|---|---|
| `/etc/nginx/nginx.conf` | Hauptkonfiguration, `include` für weitere Dateien |
| `/etc/nginx/sites-available/` | Server-Block-Definitionen |
| `/etc/nginx/sites-enabled/` | Aktive Server Blocks (Symlinks) |
| `/etc/nginx/snippets/` | Wiederverwendbare Snippets (z. B. `fastcgi-php.conf`) |
| `/etc/nginx/mime.types` | MIME-Zuordnung (.css → text/css) |
| `/var/www/html/` | Standard-**DocumentRoot** |
| `/var/log/nginx/access.log` | Access-Log |
| `/var/log/nginx/error.log` | Error-Log |

```mermaid
flowchart TB
    NC[nginx.conf] --> INC[include sites-enabled/*]
    INC --> SA[sites-available/default]
    SA --> SE[sites-enabled/default\nSymlink]
    SE --> SB[server Block\nlisten 80]
    SB --> ROOT[root /var/www/html]
```

### Standard Server Block (Auszug)

Datei `/etc/nginx/sites-available/default`:

```nginx
server {
    listen 80 default_server;
    listen [::]:80 default_server;

    root /var/www/html;
    index index.html index.htm index.nginx-debian.html;

    server_name _;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

Sites aktivieren (wie bei Apache):

```bash
sudo ln -s /etc/nginx/sites-available/default /etc/nginx/sites-enabled/
# oder: bereits vorhanden bei Standard-Installation
sudo nginx -t && sudo systemctl reload nginx
```

!!! warning "Nur einen Webserver gleichzeitig"
    Apache und NGINX binden standardmäßig beide **Port 80**. Zwei parallele Installationen führen zu „Address already in use". Für das Labor: **eine** Installation. Wechsel:

    ```bash
    sudo systemctl stop apache2 && sudo systemctl disable apache2
  # oder nginx entsprechend
    ```

---

## 4.4 systemd – Dienstverwaltung im Detail

**systemd** ist der Init-System und Dienst-Manager auf Ubuntu Server. Webserver laufen als **Units** – typisch `apache2.service` oder `nginx.service`.

### Wichtige Befehle

| Befehl | Wirkung | Wann nutzen? |
|---|---|---|
| `systemctl start apache2` | Dienst starten | Nach Installation, nach Stop |
| `systemctl stop apache2` | Dienst stoppen | Wartung, Port freigeben |
| `systemctl restart apache2` | Prozess neu starten | Nach Modul-Änderungen (mod_php) |
| `systemctl reload apache2` | Config neu laden, Verbindungen bleiben | Nach VHost-Änderung |
| `systemctl enable apache2` | Autostart beim Boot | Einmal nach Installation |
| `systemctl disable apache2` | Kein Autostart | Vor Deinstallation/Wechsel |
| `systemctl status apache2` | Status, letzte Logzeilen | Erste Diagnose |
| `systemctl is-active apache2` | Nur `active` oder nicht | Skripte/Checks |

=== "Apache"

    ```bash
    sudo systemctl status apache2
    sudo journalctl -u apache2 -n 30 --no-pager
    sudo journalctl -u apache2 -f    # Live-Log
    ```

=== "NGINX"

    ```bash
    sudo systemctl status nginx
    sudo journalctl -u nginx -n 30 --no-pager
    sudo journalctl -u nginx -f
    ```

### reload vs. restart

| Aktion | Apache | NGINX | Verbindungen |
|---|---|---|---|
| **reload** | `systemctl reload apache2` | `systemctl reload nginx` | Bestehende Clients oft ungestört |
| **restart** | `systemctl restart apache2` | `systemctl restart nginx` | Alle Verbindungen werden getrennt |

!!! info "Hinweis für Dozierende"
    Demonstrieren Sie `journalctl -u apache2 -f` während ein Teilnehmer `curl` ausführt – sichtbarer Zusammenhang zwischen Anfrage und systemd-Log. Unterscheiden Sie klar: **journalctl** = Dienst stdout/stderr; **access.log** = jede HTTP-Request-Zeile.

---

## 4.5 Konfiguration testen vor dem Reload

Fehlerhafte Config kann den Dienst beim Reload/Restart **abbrechen** – deshalb immer zuerst testen.

=== "Apache"

    ```bash
    sudo apache2ctl configtest
    # Erwartung: Syntax OK
    ```

    Bei Fehler: genannte Datei und Zeilennummer öffnen, korrigieren, erneut testen.

=== "NGINX"

    ```bash
    sudo nginx -t
    # Erwartung: syntax is ok / test is successful
    ```

    NGINX zeigt bei Fehlern oft: `nginx: [emerg] ... in /etc/nginx/sites-enabled/default:12`.

### Sicherer Workflow nach Config-Änderung

```mermaid
flowchart LR
    A([Config bearbeiten]) --> B([configtest / nginx -t])
    B -->|OK| C([systemctl reload])
    B -->|Fehler| D([Datei korrigieren])
    D --> B
    C --> E([curl / Browser testen])
```

---

## 4.6 Logs lesen und verstehen

### Access-Log – eine Zeile pro Anfrage

**Apache (combined Logformat):**

```
10.0.0.1 - - [29/Jun/2026:10:15:22 +0200] "GET /lab-test.html HTTP/1.1" 200 312 "-" "curl/8.0"
```

| Feld | Bedeutung |
|---|---|
| `10.0.0.1` | Client-IP (hier Windows-Host im NAT) |
| `GET /lab-test.html` | Methode und Pfad |
| `200` | HTTP-Statuscode |
| `312` | Antwortgröße in Bytes |
| `curl/8.0` | User-Agent |

**NGINX (ähnlich):**

```
10.0.0.1 - - [29/Jun/2026:10:15:22 +0200] "GET /lab-test.html HTTP/1.1" 200 312 "-" "curl/8.0"
```

### Error-Log

Enthält Startfehler, fehlende Dateien, Permission-Denied, später PHP-Fehler:

```
[Mon Jun 29 10:12:01.123456 2026] [core:notice] AH00094: Command line: '/usr/sbin/apache2'
```

### Live-Monitoring

```bash
sudo tail -f /var/log/apache2/access.log
# bzw. /var/log/nginx/access.log
```

Vom Host eine Anfrage senden – neue Zeile erscheint sofort.

!!! tip "Log-Rotation"
    Logs wachsen – `logrotate` rotiert sie täglich (`/etc/logrotate.d/apache2` bzw. `nginx`). Im Labor relevant für Kapitel 10 (Fehlersuche).

---

## 4.7 Eigene Testseite anlegen und verifizieren

### Test-HTML erstellen

```bash
sudo tee /var/www/html/lab-test.html <<'EOF'
<!DOCTYPE html>
<html lang="de">
<head>
  <meta charset="utf-8">
  <title>Lab-Test</title>
</head>
<body>
  <h1>Webserver läuft</h1>
  <p>VM: web-lab-01</p>
  <p>Kapitel 4 – Verifikation OK</p>
</body>
</html>
EOF
```

Rechte prüfen: Dateien unter `/var/www/html/` müssen für den Webserver lesbar sein (Standard: `www-data`).

### Verifikation – Checkliste

| Schritt | Befehl / Aktion | Erwartung |
|---|---|---|
| 1 | `curl -I http://10.0.0.10/lab-test.html` | `HTTP/1.1 200 OK` |
| 2 | Browser: gleiche URL | HTML mit „Webserver läuft" |
| 3 | `systemctl is-enabled apache2` | `enabled` |
| 4 | `sudo tail -5 /var/log/apache2/access.log` | GET mit Status 200 |
| 5 | VM neu starten, erneut curl | Dienst startet automatisch |

### index.html vs. lab-test.html

| Datei | URL | Verhalten |
|---|---|---|
| `index.html` | `http://10.0.0.10/` | Standard-Startseite |
| `lab-test.html` | `http://10.0.0.10/lab-test.html` | Explizite Testseite |

NGINX/Apache: `index` Direktive definiert, welche Datei bei `/` geladen wird.

---

## 4.8 Apache vs. NGINX – Entscheidung für das Labor

| Wenn du … | Dann eher … |
|---|---|
| XAMPP-Erfahrung mit Apache hast | **Apache** + mod_php (K5) |
| moderne PHP-FPM-Architektur lernen willst | **NGINX** + PHP-FPM (K5) |
| `.htaccess` später nutzen willst | Apache |
| minimale Config, Reverse Proxy | NGINX |

**Beide Pfade** führen zum gleichen Modulziel (CRUD-Admin in K9). Dokumentiere deine Wahl in der Kurzdoku.

```mermaid
flowchart TB
    subgraph ApachePath["Pfad Apache"]
        A1[apache2] --> A2[mod_php in K5]
    end
    subgraph NginxPath["Pfad NGINX"]
        N1[nginx] --> N2[php-fpm in K5]
    end
    A2 --> APP[PHP-Webapp K9]
    N2 --> APP
```

---

## 4.9 Häufige Probleme und Lösungen

| Symptom | Mögliche Ursache | Lösung |
|---|---|---|
| `curl` timeout vom Host | VM down, falsche IP, kein NAT | Kapitel 3: ping, SSH |
| `Connection refused` Port 80 | Webserver nicht gestartet | `systemctl start apache2` |
| `Address already in use` | Zweiter Webserver auf Port 80 | Einen Dienst stoppen/disable |
| 403 Forbidden | Rechte, DocumentRoot, Index | `ls -la /var/www/html`, Config |
| 404 Not Found | Dateiname/Pfad falsch | URL und Dateipfad vergleichen |
| Configtest schlägt fehl | Syntax, fehlende `}` | Zeilennummer in Meldung |
| Nach Reload „failed" | Config-Fehler | `journalctl -u apache2 -n 50` |
| Alte Seite im Browser | Cache | Hard Refresh, `curl -I` |
| Apache startet nicht nach Boot | nicht enabled | `systemctl enable apache2` |

### Port und Lauschen prüfen (in der VM)

```bash
ss -tlnp | grep ':80'
```

Erwartung: `apache2` oder `nginx` auf `0.0.0.0:80`.

---

## 4.10 Dokumentationsvorlage für Kapitel 4–10

Lege eine Datei `lab-webserver-doku.md` (oder Notion/Word) an:

| Feld | Dein Wert |
|---|---|
| VM-IP | 10.0.0.10 |
| Webserver | Apache **oder** NGINX |
| Paketname | apache2 / nginx |
| systemd-Unit | apache2 / nginx |
| Config-Hauptpfad | /etc/apache2/ / /etc/nginx/ |
| DocumentRoot | /var/www/html/ |
| Access-Log | vollständiger Pfad |
| Error-Log | vollständiger Pfad |
| Test-URL | http://10.0.0.10/lab-test.html |

---

## 4.11 Begriffe-Glossar (Referenz)

| Begriff | Erklärung |
|---|---|
| **Daemon** | Hintergrunddienst (apache2, nginx) |
| **DocumentRoot** | Wurzelverzeichnis für URL-Pfade einer Site |
| **Virtual Host** | Apache-Configblock für eine Domain/Site |
| **Server Block** | NGINX-Äquivalent zum Virtual Host |
| **systemd** | Init-System und Dienst-Manager auf Linux |
| **Unit** | systemd-Dienstdefinition (`.service`) |
| **reload** | Config neu laden ohne vollen Neustart |
| **Access-Log** | Protokoll aller HTTP-Anfragen |
| **Error-Log** | Server- und Applikationsfehler |
| **MIME-Type** | Content-Type für Dateitypen (.html, .css) |
| **Port 80** | Standard-HTTP-Port |

---

## Kurzübungen

{{ task(file="tasks/tag4_01.yaml") }}

{{ task(file="tasks/tag4_02.yaml") }}

{{ task(file="tasks/tag4_03.yaml") }}

---

## Workshop

{{ task(file="tasks/workshop_k4.yaml") }}
