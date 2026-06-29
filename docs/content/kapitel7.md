# Kapitel 7 – Virtual Hosts & Umgebungen trennen

<div class="kurs-progress">
  <div class="step done"></div>
  <div class="step done"></div>
  <div class="step done"></div>
  <div class="step done"></div>
  <div class="step done"></div>
  <div class="step done"></div>
  <div class="step active"></div>
  <div class="step"></div>
  <div class="step"></div>
  <div class="step"></div>
</div>

<div class="lernziele" markdown>
<h3>Was du in diesem Kapitel lernst</h3>

- Wie **Virtual Hosts** (Apache) und **Server Blocks** (NGINX) funktionieren
- Wie du mehrere Domains/Projekte mit eigenen **DocumentRoots** betreibst
- Wie du Entwicklungs- (XAMPP) und Produktions-Konfiguration sauber trennst
- Wie du lokale Hostnamen für Tests einrichtest
</div>

---

## So gehst du vor

1. Lege einen zweiten Virtual Host für die Beispiel-Webapp an.
2. Trenne Config-Dateien und Umgebungsvariablen nach dev/prod.
3. Teste beide Hosts im Browser.
4. Bearbeite **Kurzübungen** und **Workshop**.

!!! info "Hinweis für Dozierende"
    Dieses Kapitel verbindet **Kapitel 2 (XAMPP)** mit **Kapitel 6 (MariaDB auf VM)**. Planen Sie **2–3 UE**: (1) VHost-Konzept & Apache/NGINX-Konfiguration, (2) hosts-Datei & Browser-Test, (3) `.env`, 12-Factor und Dev/Prod-Matrix. Viele Fehler entstehen durch falsche DocumentRoot-Pfade – lassen Sie `apache2ctl -S` bzw. `nginx -T` live zeigen.

---

## 7.1 Warum Virtual Hosts?

Ein physischer Server (bzw. eine VM) kann **mehrere Websites** parallel bedienen. Der Webserver entscheidet anhand des **Hostnamens** in der HTTP-Anfrage (`Host: webapp.lab.local`), welche Konfiguration und welches DocumentRoot gilt.

```mermaid
flowchart TB
    B([Browser\nHost: webapp.lab.local]) --> W{Webserver}
    W -->|webapp.lab.local| V1[/var/www/webapp/public]
    W -->|admin.webapp.lab.local| V2[/var/www/webapp-admin/public]
    W -->|default / unbekannt| V0[/var/www/html]
```

| Begriff Apache | Begriff NGINX | Bedeutung |
|---|---|---|
| Virtual Host | Server Block | Konfiguration für eine Site |
| `sites-available/` | `sites-available/` | Alle definierten Sites |
| `sites-enabled/` | `sites-enabled/` | Aktive Sites (Symlinks) |
| `ServerName` | `server_name` | Primärer Hostname |
| `DocumentRoot` | `root` | Verzeichnis für statische/PHP-Dateien |

!!! info "Hinweis für Dozierende"
    Betonen Sie: **Ein Server, viele Sites** ist Standard in Shared Hosting und Cloud – nicht nur ein Labor-Trick. Der Host-Header ist der Schlüssel; ohne korrekten Hostnamen landet die Anfrage im **Default-VHost** (oft `/var/www/html`).

---

## 7.2 Apache Virtual Host – im Detail

### Projekt auf der VM vorbereiten

```bash
sudo mkdir -p /var/www/webapp/public
sudo cp -r ~/webapp/* /var/www/webapp/   # oder git clone / rsync
sudo chown -R www-data:www-data /var/www/webapp
sudo find /var/www/webapp -type d -exec chmod 755 {} \;
sudo find /var/www/webapp -type f -exec chmod 644 {} \;
```

### Virtual-Host-Datei anlegen

Datei `/etc/apache2/sites-available/webapp.conf`:

```apache
<VirtualHost *:80>
    ServerName webapp.lab.local
    ServerAdmin admin@lab.local
    DocumentRoot /var/www/webapp/public

    <Directory /var/www/webapp/public>
        Options -Indexes +FollowSymLinks
        AllowOverride All
        Require all granted
    </Directory>

    # Sensible Dateien blockieren
    <FilesMatch "^\.">
        Require all denied
    </FilesMatch>

    ErrorLog ${APACHE_LOG_DIR}/webapp-error.log
    CustomLog ${APACHE_LOG_DIR}/webapp-access.log combined

    # PHP-FPM (falls mod_php nicht genutzt wird):
    # <FilesMatch \.php$>
    #     SetHandler "proxy:unix:/run/php/php8.3-fpm.sock|fcgi://localhost"
    # </FilesMatch>
</VirtualHost>
```

### Wichtige Direktiven erklärt

| Direktive | Wirkung |
|---|---|
| `<VirtualHost *:80>` | Lauscht auf Port 80, alle Interfaces |
| `ServerName` | Hostname für Matching |
| `DocumentRoot` | Nur `public/` – nicht Projekt-Root! |
| `Options -Indexes` | Kein Directory Listing |
| `AllowOverride All` | `.htaccess` erlaubt (Rewrites) |
| `Require all granted` | Zugriff für alle Clients erlaubt |
| `<FilesMatch "^\.">` | Dotfiles (`.env`) blockieren |

### Site aktivieren

```bash
sudo a2ensite webapp.conf
sudo a2dissite 000-default.conf    # optional: Default deaktivieren
sudo apache2ctl configtest
sudo systemctl reload apache2
sudo apache2ctl -S                 # Übersicht aller VHosts
```

Erwartung bei `apache2ctl -S`:

```
*:80                   webapp.lab.local (/etc/apache2/sites-enabled/webapp.conf:1)
```

---

## 7.3 NGINX Server Block – im Detail

NGINX nutzt **Server Blocks** statt Virtual Hosts – funktional identisch, andere Syntax.

### Server Block anlegen

Datei `/etc/nginx/sites-available/webapp`:

```nginx
server {
    listen 80;
    listen [::]:80;
    server_name webapp.lab.local;
    root /var/www/webapp/public;
    index index.php index.html;

    # Dotfiles und versteckte Verzeichnisse blockieren
    location ~ /\. {
        deny all;
        return 404;
    }

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location ~ \.php$ {
        include snippets/fastcgi-php.conf;
        fastcgi_pass unix:/run/php/php8.3-fpm.sock;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
    }

    access_log /var/log/nginx/webapp-access.log;
    error_log  /var/log/nginx/webapp-error.log warn;
}
```

### Aktivieren und testen

```bash
sudo ln -sf /etc/nginx/sites-available/webapp /etc/nginx/sites-enabled/
sudo rm -f /etc/nginx/sites-enabled/default   # optional
sudo nginx -t
sudo systemctl reload nginx
```

| Apache | NGINX | Hinweis |
|---|---|---|
| `DocumentRoot` | `root` | Pfad zur DocumentRoot |
| `AllowOverride` | nicht nötig | Rewrites direkt in Config |
| `mod_rewrite` | `try_files` | Front-Controller-Pattern |
| `a2ensite` | `ln -s sites-available/` | Aktivierung per Symlink |
| `apache2ctl -S` | `nginx -T` | Gesamtkonfiguration anzeigen |

### Default-Server und Fallback

Wenn der `Host`-Header keiner `server_name`-Direktive entspricht, bedient NGINX den **default_server** (erster Block mit `listen 80 default_server`). Apache nutzt den ersten VHost in der alphabetischen Reihenfolge der aktivierten Sites.

!!! warning "Nur einen Webserver auf Port 80"
    Apache **und** NGINX können nicht gleichzeitig Port 80 binden. Im Modul wählt ihr **einen** Stack (Apache+mod_php oder NGINX+PHP-FPM) – dokumentiert das in eurer Labor-Doku.

---

## 7.4 Lokale Hostnamen – die hosts-Datei

Im NAT-Labor hat die VM oft eine **private IP** (z. B. `10.0.0.10`). Es gibt keinen öffentlichen DNS-Eintrag für `webapp.lab.local`. Die **hosts-Datei** mappt Hostnamen manuell auf IPs – nur auf dem Client, der testet.

### Windows-Host

Datei `C:\Windows\System32\drivers\etc\hosts` (Editor **als Administrator**):

```
10.0.0.10   webapp.lab.local
10.0.0.10   admin.webapp.lab.local
```

### Linux/macOS

Datei `/etc/hosts`:

```
10.0.0.10   webapp.lab.local admin.webapp.lab.local
```

### VM-IP ermitteln

```bash
ip -4 addr show | grep inet
# oder
hostname -I
```

### Test im Browser und per Kommandozeile

```bash
# Windows PowerShell:
ping webapp.lab.local
curl http://webapp.lab.local/db-test.php

# Prüfen, welcher Host-Header ankommt:
curl -H "Host: webapp.lab.local" http://10.0.0.10/
```

| Problem | Ursache | Lösung |
|---|---|---|
| „Server not found" | hosts-Eintrag fehlt/falsch | IP und Schreibweise prüfen |
| Falsche Seite (Default) | VHost nicht aktiv | `a2ensite` / NGINX-Symlink |
| Alte Seite im Cache | Browser-Cache | Hard Refresh (Ctrl+F5) |
| Ping OK, HTTP nicht | Firewall / Webserver down | UFW (Kap. 8), `systemctl status` |

!!! tip "Mehrere VHosts"
    Du kannst `admin.webapp.lab.local` auf ein separates DocumentRoot (`/var/www/webapp-admin/public`) zeigen – z. B. für die CRUD-Oberfläche aus Kapitel 9. Beide Hostnamen zeigen auf dieselbe IP; der Webserver unterscheidet per `Host`-Header.

---

## 7.5 Die 12-Factor-App – Konfiguration in der Umgebung

Die [12-Factor-App](https://12factor.net/de/config) ist ein Leitfaden für moderne, cloud-fähige Anwendungen. Für dieses Modul ist vor allem **Factor III: Config** relevant:

> Speichere Konfiguration in der **Umgebung** – nicht im Code-Repository.

| Factor (Auswahl) | Bedeutung für euer Modul |
|---|---|
| **III – Config** | DB-Passwörter, API-Keys in `.env`, nicht in Git |
| **V – Build/Release/Run** | Code bauen → Release mit Config → Run auf VM |
| **X – Dev/prod parity** | Gleiche Projektstruktur lokal und auf der VM |
| **XI – Logs** | Logs als Event-Stream (Dateien unter `/var/log/`) |

```mermaid
flowchart LR
    subgraph Git["Git Repository"]
        C[Code]
        E[.env.example]
        G[.gitignore]
    end
    subgraph VM["Produktions-VM"]
        ENV[".env (manuell)"]
        APP[Webapp]
    end
    C --> APP
    E -.->|Vorlage| ENV
    ENV --> APP
```

**Was gehört in Git?** Code, `config.dev.php` (ohne Prod-Secrets), `.env.example`, Schema-SQL.

**Was gehört NICHT in Git?** `.env`, echte Passwörter, private Keys, `db-test.php` mit Debug-Ausgabe.

---

## 7.6 Dev vs. Prod – Konfigurationstrennung

Die gleiche Webapp läuft lokal in **XAMPP (Dev)** und auf der **Ubuntu-VM (Prod)** – mit unterschiedlichen Parametern.

### Vergleichstabelle

| Ebene | Entwicklung (XAMPP) | Produktion (VM) |
|---|---|---|
| Hostname | `localhost:8080` | `webapp.lab.local` |
| DocumentRoot | `C:\xampp\htdocs\webapp\public` | `/var/www/webapp/public` |
| Datenbank | `webapp_dev` | `webapp` |
| DB-User | `webapp@localhost` | `webapp_user@localhost` |
| DB-Passwort | einfach, dokumentiert | stark, nur in `.env` |
| Config-Quelle | `config/config.dev.php` | `.env` + `config.prod.php` |
| `display_errors` | On | **Off** |
| TLS | meist HTTP | HTTP (Kap. 9: HTTPS) |
| phpMyAdmin | erlaubt (lokal) | **nicht installieren** |
| Secrets in Git | `.env.example` only | `.env` auf Server manuell |

### .env auf der VM (nicht in Git)

Datei `/var/www/webapp/.env`:

```env
APP_ENV=prod
APP_DEBUG=false
DB_HOST=localhost
DB_NAME=webapp
DB_USER=webapp_user
DB_PASS=StarkesPasswort!
```

Datei `.env.example` (im Git – **ohne echte Secrets**):

```env
APP_ENV=dev
APP_DEBUG=true
DB_HOST=localhost
DB_NAME=webapp_dev
DB_USER=webapp
DB_PASS=changeme
```

`.gitignore`:

```
.env
/vendor/
/public/db-test.php
```

### .env in PHP laden

**Variante A – manuell (ohne Composer):**

```php
<?php
declare(strict_types=1);

$envFile = __DIR__ . '/../.env';
if (is_readable($envFile)) {
    foreach (file($envFile, FILE_IGNORE_NEW_LINES | FILE_SKIP_EMPTY_LINES) as $line) {
        $line = trim($line);
        if ($line === '' || str_starts_with($line, '#')) {
            continue;
        }
        if (str_contains($line, '=')) {
            putenv($line);
        }
    }
}
```

### Umgebungsabhängige Config wählen

Datei `config/bootstrap.php`:

```php
<?php
declare(strict_types=1);

require __DIR__ . '/load-env.php';

$env = getenv('APP_ENV') ?: 'dev';

return match ($env) {
    'prod' => require __DIR__ . '/config.prod.php',
    default => require __DIR__ . '/config.dev.php',
};
```

Datei `config/config.prod.php`:

```php
<?php
return [
    'db' => [
        'host' => getenv('DB_HOST') ?: 'localhost',
        'name' => getenv('DB_NAME') ?: 'webapp',
        'user' => getenv('DB_USER') ?: 'webapp_user',
        'pass' => getenv('DB_PASS') ?: '',
        'charset' => 'utf8mb4',
    ],
    'app' => [
        'env' => 'prod',
        'debug' => false,
        'base_url' => 'http://webapp.lab.local',
    ],
];
```

### Dateirechte für .env

```bash
sudo chown www-data:www-data /var/www/webapp/.env
sudo chmod 600 /var/www/webapp/.env
```

!!! warning "Secrets niemals committen"
    Ein einmal gepushter API-Key oder DB-Passwort gilt als **kompromittiert** – rotieren, nicht nur aus dem nächsten Commit entfernen. Nutzt `git log -p` zur Kontrolle und `.env.example` als Dokumentation der benötigten Variablen.

---

## 7.7 Deploy-Workflow – von Dev zur VM

Typische Schritte auf der VM (Kapitel 10 vertieft das):

```bash
cd /var/www/webapp && git pull origin main
# .env prüfen / anlegen
sudo chown -R www-data:www-data /var/www/webapp
sudo systemctl reload apache2   # oder nginx
```

| Schritt | Dev | Prod |
|---|---|---|
| Code aktualisieren | Datei speichern | `git pull` / CI-Deploy |
| Config anpassen | `config.dev.php` | `.env` auf Server |
| DB-Migration | phpMyAdmin / SQL | `mysql < migration.sql` |

---

## 7.8 Häufige Probleme und Lösungen

| Symptom | Mögliche Ursache | Lösung |
|---|---|---|
| Apache Default-Seite statt Webapp | VHost nicht aktiv / falscher ServerName | `a2ensite webapp.conf`; hosts-Datei |
| 403 Forbidden | DocumentRoot-Rechte | `www-data` Owner; `Require all granted` |
| 404 bei PHP | DocumentRoot zeigt auf Projekt-Root | Pfad auf `public/` korrigieren |
| NGINX: „File not found" | `SCRIPT_FILENAME` falsch | `fastcgi_param` prüfen |
| `.env` im Browser sichtbar | Kein Block für Dotfiles | `<FilesMatch>` / `location ~ /\.` |
| DB-Verbindung schlägt fehl | `.env` nicht geladen | `putenv`/Dotenv vor PDO-Aufruf |
| `getenv('DB_PASS')` leer | PHP-FPM ohne Env-Vars | `.env` manuell laden, nicht nur Apache SetEnv |
| Zwei Sites, eine antwortet | Default-VHost fängt ab | `ServerName` exakt wie in hosts |
| Nach git pull weiße Seite | Prod-Config fehlt | `.env` auf VM prüfen, Logs lesen |

### Diagnose-Befehle

```bash
# Apache
sudo apache2ctl -S
sudo tail -f /var/log/apache2/webapp-error.log

# NGINX
sudo nginx -t
sudo tail -f /var/log/nginx/webapp-error.log

# Welche IP hat die VM?
ip -4 addr show eth0
```

---

## Kurzübungen

{{ task(file="tasks/tag7_01.yaml") }}

{{ task(file="tasks/tag7_02.yaml") }}

{{ task(file="tasks/tag7_03.yaml") }}

---

## Workshop

{{ task(file="tasks/workshop_k7.yaml") }}
