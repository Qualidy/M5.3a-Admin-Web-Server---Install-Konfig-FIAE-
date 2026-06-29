# Kapitel 5 – PHP einbinden (mod_php & PHP-FPM)

<div class="kurs-progress">
  <div class="step done"></div>
  <div class="step done"></div>
  <div class="step done"></div>
  <div class="step done"></div>
  <div class="step active"></div>
  <div class="step"></div>
  <div class="step"></div>
  <div class="step"></div>
  <div class="step"></div>
  <div class="step"></div>
</div>

<div class="lernziele" markdown>
<h3>Was du in diesem Kapitel lernst</h3>

- Den **technischen Unterschied** zwischen **mod_php** (Apache) und **PHP-FPM** (NGINX/Apache) – Prozessmodell, Isolierung, Performance
- Wie du **PHP** und benötigte **Extensions** installierst und an deinen Webserver aus Kapitel 4 anbindest
- Wo **php.ini** und **Pool-Konfiguration** liegen und welche Einstellungen für **Produktion** Pflicht sind
- Wie der **Request-Flow** vom Browser bis zur PHP-Ausführung und zurück abläuft
- Wie du PHP mit **test.php**, `php --ini` und Logs verifizierst und typische Integration-Fehler löst
</div>

---

## So gehst du vor

1. Öffne SSH zur Lab-VM – Webserver aus Kapitel 4 muss laufen (`curl -I http://10.0.0.10`).
2. Installiere **PHP** und Extensions (`mysql`, `mbstring`, `xml`) passend zu Apache **oder** NGINX.
3. Binde PHP an: **mod_php** (Apache) oder **PHP-FPM + FastCGI** (NGINX).
4. Erstelle `test.php`, rufe sie auf, prüfe Version und `php_uname()`.
5. Setze **php.ini** für Produktion: `display_errors Off`, `log_errors On`, `date.timezone`.
6. Beschreibe den **Request-Flow** in deiner Doku und bearbeite **Kurzübungen** und **Workshop**.

!!! info "Hinweis für Dozierende"
    Planen Sie **2–3 UE**: (1) Architektur mod_php vs. FPM mit Diagramm, (2) Installation beider Pfade in parallelen Gruppen, (3) php.ini Prod vs. Dev (Vergleich mit Kapitel 2). **phpinfo()** kurz zeigen, dann löschen und Begründung wiederholen. Häufiger Fehler: falsche PHP-Version im FPM-Socket (`php8.3-fpm.sock` vs. 8.2) – `ls /run/php/` live demonstrieren. Nach php.ini-Änderung: Apache **restart**, FPM **reload/restart** – nicht nur Browser-Refresh.

---

## 5.1 Warum PHP serverseitig?

**PHP** generiert HTML (und JSON) **auf dem Server**. Der Browser erhält das Ergebnis – Quellcode und DB-Zugangsdaten bleiben auf der VM. In diesem Modul: Login, CRUD für Artikel und Benutzer (Kapitel 9).

Der Webserver liefert **statische** Dateien direkt. Für `.php`-Dateien braucht er eine **Brücke** zur PHP-Runtime – entweder **mod_php** oder **PHP-FPM**.

```mermaid
flowchart LR
    C([Client]) --> W([Webserver])
    W -->|\.html, .css| FS([Dateisystem])
    W -->|\.php| PHP([PHP Runtime])
    PHP --> FS
    PHP --> DB([MariaDB\nKapitel 6])
```

---

## 5.2 mod_php mit Apache – Deep Dive

### Was ist mod_php?

**mod_php** ist ein **Apache-Modul** (`libapache2-mod-php`). PHP wird **in den Apache-Worker-Prozessen** geladen – jede Anfrage an `.php` wird vom selben Prozess interpretiert, der auch HTTP bedient.

```mermaid
flowchart TB
    subgraph ApacheWorker["Apache Worker-Prozess"]
        AP[httpd Worker]
        MOD[mod_php Modul]
        AP --- MOD
        MOD --> SKRIPT[PHP-Skript ausführen]
    end
    Client([Client]) --> AP
    SKRIPT --> Response([HTML Response])
```

| Merkmal | mod_php |
|---|---|
| Prozessmodell | PHP **im** Apache-Prozess |
| Konfiguration | Apache-Module, `/etc/php/8.x/apache2/` |
| Dienste | nur `apache2` (PHP kein eigener Dienst) |
| Typisch | Shared Hosting, XAMPP, Ubuntu + Apache |
| Reload nach php.ini | **Apache restart** nötig |

### Installation

```bash
sudo apt update
sudo apt install php libapache2-mod-php php-mysql php-xml php-mbstring -y
sudo systemctl restart apache2
```

Paket `libapache2-mod-php` aktiviert das Modul automatisch. Prüfen:

```bash
apache2ctl -M | grep php
# php_module (shared)
php -v
```

### Wie Apache .php-Dateien erkennt

Standard in Ubuntu: Datei `/etc/apache2/mods-available/dir.conf` und PHP-Handler über `mod_php`. Anfragen an `/test.php` werden an das PHP-Modul übergeben, nicht als Text ausgeliefert.

!!! warning "PHP als Text sichtbar"
    Wenn im Browser `<?php echo ...` als Klartext erscheint: mod_php nicht geladen oder Datei nicht `.php`. `apache2ctl -M | grep php` prüfen.

---

## 5.3 PHP-FPM mit NGINX – Deep Dive

### Was ist PHP-FPM?

**PHP-FPM (FastCGI Process Manager)** läuft als **eigener systemd-Dienst**. Er verwaltet einen **Pool** von PHP-Worker-Prozessen. NGINX (oder Apache mit `proxy_fcgi`) leitet `.php`-Anfragen per **FastCGI** an FPM – nicht an ein eingebettetes Modul.

```mermaid
flowchart TB
    C([Client]) --> N([NGINX])
    N -->|statisch| FS([Dateisystem])
    N -->|FastCGI\nUnix-Socket| FPM([php-fpm Pool\nwww])
    FPM --> W1[PHP Worker 1]
    FPM --> W2[PHP Worker 2]
    W1 --> SKRIPT[Skript ausführen]
    SKRIPT --> N
    N --> C
```

| Merkmal | PHP-FPM |
|---|---|
| Prozessmodell | **Getrennte** PHP-Worker |
| Konfiguration | `/etc/php/8.x/fpm/pool.d/www.conf`, php.ini unter `fpm/` |
| Dienste | `nginx` + `php8.3-fpm` (Version beachten!) |
| Typisch | NGINX, moderne PHP-Deployments |
| Reload nach php.ini | `systemctl restart php8.3-fpm` |

### Installation

```bash
sudo apt update
sudo apt install php-fpm php-mysql php-xml php-mbstring -y
sudo systemctl enable --now php8.3-fpm
sudo systemctl status php8.3-fpm
```

**PHP-Version prüfen** – Socket-Pfad hängt davon ab:

```bash
php -v
ls /run/php/
# php8.3-fpm.sock oder php8.2-fpm.sock
```

### NGINX Server Block – PHP-Location

Bearbeite `/etc/nginx/sites-available/default` (Auszug):

```nginx
server {
    listen 80;
    root /var/www/html;
    index index.php index.html;

    location / {
        try_files $uri $uri/ =404;
    }

    location ~ \.php$ {
        include snippets/fastcgi-php.conf;
        fastcgi_pass unix:/run/php/php8.3-fpm.sock;
    }

    location ~ /\.ht {
        deny all;
    }
}
```

**Socket-Pfad** muss exakt passen – bei 8.2: `php8.2-fpm.sock`.

```bash
sudo nginx -t
sudo systemctl reload nginx
```

### PHP-FPM Pool (Kurzüberblick)

Datei `/etc/php/8.3/fpm/pool.d/www.conf`:

| Einstellung | Bedeutung |
|---|---|
| `listen = /run/php/php8.3-fpm.sock` | Socket für FastCGI |
| `user = www-data` | Prozess-User (wie NGINX) |
| `pm = dynamic` | Worker dynamisch skalieren |
| `pm.max_children` | Max. parallele PHP-Prozesse |

!!! info "PHP-FPM auch mit Apache"
    In Produktion nutzt man PHP-FPM oft auch mit Apache über `proxy_fcgi` und `SetHandler` – bessere **Prozessisolierung** als mod_php. Für das Lab bei Apache-Wahl reicht **mod_php**; FPM+Apache ist optionaler Vertiefungspfad.

---

## 5.4 mod_php vs. PHP-FPM – Vergleichstabelle

| Kriterium | mod_php | PHP-FPM |
|---|---|---|
| Webserver (typisch) | Apache | NGINX (auch Apache möglich) |
| PHP-Prozesse | In Apache-Workern | Eigener Pool |
| Speicher | Apache+PHP kombiniert | Getrennt messbar |
| Crash-Isolierung | PHP-Crash kann Worker killen | Webserver bleibt oft stabil |
| Konfiguration | Einfacher (ein Dienst) | Zwei Dienste + FastCGI |
| Performance High Traffic | oft schlechter | oft besser skalierbar |
| XAMPP-Vergleich | **identisch** (mod_php) | NGINX-Pfad im Modul |

```mermaid
flowchart TB
    subgraph Apache_mod_php["Apache + mod_php"]
        A1[Client] --> A2[Apache-Prozess\nmit PHP-Modul]
        A2 --> A3[PHP-Skript]
        A3 --> A2
        A2 --> A1
    end
    subgraph NGINX_FPM["NGINX + PHP-FPM"]
        N1[Client] --> N2[NGINX]
        N2 -->|FastCGI| N3[PHP-FPM Pool]
        N3 --> N4[PHP-Skript]
        N4 --> N3
        N3 --> N2
        N2 --> N1
    end
```

---

## 5.5 PHP-Extensions installieren

Extensions erweitern PHP um Funktionen – für das Modul **Pflicht**:

| Paket (Ubuntu) | Extension | Zweck im Modul |
|---|---|---|
| `php-mysql` | `pdo_mysql` | MariaDB / PDO (K6, K9) |
| `php-mbstring` | `mbstring` | UTF-8, String-Funktionen |
| `php-xml` | `xml`, `dom` | XML/HTML-Verarbeitung |
| `php-fpm` | – | nur NGINX-Pfad |
| `libapache2-mod-php` | – | nur Apache-Pfad |

Installation (Beispiel, beide Pfade):

```bash
sudo apt install php-mysql php-xml php-mbstring -y
```

**Geladene Extensions prüfen:**

```bash
php -m | grep -E 'pdo|mysql|mbstring|xml'
```

In PHP-Skript:

```php
<?php
print_r(PDO::getAvailableDrivers());
```

---

## 5.6 php.ini – Struktur und wichtige Einstellungen

PHP liest Konfiguration aus **php.ini** und Snippets in `conf.d/`. CLI (`php` im Terminal) und Web (mod_php/FPM) können **unterschiedliche** ini-Dateien nutzen!

### Pfade finden

```bash
php --ini
```

Typische Ausgabe:

```
Configuration File (php.ini) Path: /etc/php/8.3/cli
Loaded Configuration File:         /etc/php/8.3/cli/php.ini
Scan for additional .ini files in: /etc/php/8.3/cli/conf.d
```

Für **Web**:

=== "Apache mod_php"

    Hauptdatei: `/etc/php/8.3/apache2/php.ini`
    Snippets: `/etc/php/8.3/apache2/conf.d/*.ini`

=== "PHP-FPM"

    Hauptdatei: `/etc/php/8.3/fpm/php.ini`
    Snippets: `/etc/php/8.3/fpm/conf.d/*.ini`

### Entwicklung vs. Produktion (VM)

| Direktive | Entwicklung (XAMPP K2) | Produktion (VM) | Bedeutung |
|---|---|---|---|
| `display_errors` | On | **Off** | Fehler im Browser – Prod: Informationsleck |
| `display_startup_errors` | On | **Off** | Startfehler nicht anzeigen |
| `log_errors` | On | **On** | Fehler in Logdatei |
| `error_log` | optional | `/var/log/php/error.log` | Ziel der Fehlerlogs |
| `error_reporting` | E_ALL | E_ALL & ~E_DEPRECATED | Welche Fehlertypen |
| `upload_max_filesize` | 20M | nach Bedarf | Max. Upload |
| `post_max_size` | 20M | nach Bedarf | Max. POST-Body |
| `max_execution_time` | 30 | 30 | Script-Timeout (Sekunden) |
| `memory_limit` | 128M | 128M–256M | RAM pro Script |
| `date.timezone` | Europe/Berlin | **Europe/Berlin** | Ohne TZ: falsche Zeiten in Logs |

### Produktions-Snippets anlegen

Log-Verzeichnis:

```bash
sudo mkdir -p /var/log/php
sudo chown www-data:www-data /var/log/php
```

Datei `/etc/php/8.3/fpm/conf.d/99-prod.ini` (FPM) oder `.../apache2/conf.d/99-prod.ini` (mod_php):

```ini
display_errors = Off
display_startup_errors = Off
log_errors = On
error_log = /var/log/php/error.log
date.timezone = Europe/Berlin
```

**Wirksam machen:**

=== "Apache mod_php"

    ```bash
    sudo systemctl restart apache2
    ```

=== "PHP-FPM"

    ```bash
    sudo systemctl restart php8.3-fpm
    sudo systemctl reload nginx
    ```

!!! warning "Nur CLI php.ini bearbeitet"
    Häufiger Fehler: `php --ini` zeigt CLI-Pfad – Web nutzt `apache2` oder `fpm` Unterverzeichnis. Im Browser `test.php` mit `php_ini_loaded_file()` prüfen.

---

## 5.7 Request-Flow – Schritt für Schritt

### Apache + mod_php

```mermaid
sequenceDiagram
    participant B as Browser
    participant A as Apache + mod_php
    participant F as Dateisystem

    B->>A: GET /test.php HTTP/1.1
    Note over A: Virtual Host, DocumentRoot
    A->>F: /var/www/html/test.php lesen
    A->>A: mod_php interpretiert Skript
    A-->>B: HTTP 200 + HTML Body
    Note over A: access.log Zeile geschrieben
```

1. Client sendet HTTP-Request an Port 80.
2. Apache wählt Virtual Host, mappt URL auf Pfad unter DocumentRoot.
3. Handler für `.php` → mod_php führt Skript im Apache-Worker aus.
4. PHP gibt Output (echo) an Apache zurück.
5. Apache sendet HTTP-Response; schreibt Access-Log.

### NGINX + PHP-FPM

```mermaid
sequenceDiagram
    participant B as Browser
    participant N as NGINX
    participant F as PHP-FPM
    participant FS as Dateisystem

    B->>N: GET /test.php
    N->>N: location ~ \.php$ match
    N->>F: FastCGI Request (Socket)
    F->>FS: Skript laden & ausführen
    F-->>N: FastCGI Response (stdout)
    N-->>B: HTTP 200 + Body
```

1. NGINX empfängt Request – statische Dateien direkt, `.php` an FastCGI.
2. FastCGI übergibt Script-Pfad, Umgebungsvariablen an FPM.
3. FPM-Worker führt PHP aus, gibt Ergebnis an NGINX.
4. NGINX liefert an Client; beide schreiben Logs (nginx + optional php).

**Textbeschreibung für Workshop (4–6 Sätze):**

Der Browser sendet eine HTTP-Anfrage an die VM-IP. Der Webserver (Apache oder NGINX) nimmt die Verbindung auf Port 80 entgegen und ermittelt die Datei im DocumentRoot. Bei `.php` wird die Anfrage an PHP übergeben – bei Apache direkt über mod_php im selben Prozess, bei NGINX über FastCGI an den php-fpm-Dienst. PHP führt das Skript aus und erzeugt HTML. Der Webserver sendet die HTTP-Antwort zurück an den Browser und protokolliert die Anfrage im Access-Log.

---

## 5.8 test.php erstellen und verifizieren

Datei `/var/www/html/test.php`:

```php
<?php
declare(strict_types=1);

header('Content-Type: text/plain; charset=utf-8');

echo 'PHP ' . PHP_VERSION . ' läuft' . PHP_EOL;
echo 'SAPI: ' . php_sapi_name() . PHP_EOL;
echo 'System: ' . php_uname() . PHP_EOL;
echo 'ini: ' . php_ini_loaded_file() . PHP_EOL;
```

| SAPI-Wert | Bedeutung |
|---|---|
| `apache2handler` | mod_php unter Apache |
| `fpm-fcgi` | PHP-FPM |

Aufruf: `http://10.0.0.10/test.php` oder `curl http://10.0.0.10/test.php`

### phpinfo() – nur kurz!

```php
<?php phpinfo();
```

Zeigt komplette Konfiguration – **nach Test löschen**. Nie auf Prod lassen, nie committen.

### Verifikations-Checkliste

| Check | Befehl / Aktion | Erwartung |
|---|---|---|
| Webserver läuft | `curl -I http://10.0.0.10` | 200 OK |
| PHP antwortet | `curl http://10.0.0.10/test.php` | PHP-Version, SAPI |
| Extensions | `php -m` in SSH | pdo_mysql, mbstring, xml |
| display_errors | absichtlicher Fehler in temp.php | Keine Fehler im Browser (Prod) |
| error_log | Fehler provozieren | Eintrag in `/var/log/php/error.log` |
| Nach Reboot | VM neu starten | test.php weiter erreichbar |

---

## 5.9 Häufige Probleme und Lösungen

| Symptom | Mögliche Ursache | Lösung |
|---|---|---|
| PHP-Quellcode im Browser | mod_php fehlt / NGINX ohne FPM | Module/Socket prüfen |
| 502 Bad Gateway (NGINX) | FPM down, falscher Socket | `systemctl status php8.3-fpm`, Pfad in nginx |
| 404 bei test.php | Datei nicht in DocumentRoot | `ls /var/www/html/` |
| Blank page | Fatal error, display_errors Off | error_log lesen |
| PDO „could not find driver" | php-mysql fehlt | `apt install php-mysql`, Dienst restart |
| php.ini ohne Wirkung | falsche ini (CLI vs fpm) | `php_ini_loaded_file()` in test.php |
| Permission denied in log | Logpfad/Rechte | `chown www-data` auf `/var/log/php` |
| Apache nach PHP-Install down | Modul-Konflikt | `journalctl -u apache2 -n 30` |

### NGINX 502 debuggen

```bash
sudo tail -20 /var/log/nginx/error.log
sudo systemctl status php8.3-fpm
ls -la /run/php/
```

Typische Meldung: `connect() to unix:/run/php/php8.3-fpm.sock failed` → Socket-Name in Config korrigieren.

### Apache mod_php debuggen

```bash
apache2ctl -M | grep php
sudo tail -20 /var/log/apache2/error.log
```

---

## 5.10 Vorbereitung für Kapitel 6 (MariaDB)

Nach diesem Kapitel sollte auf der VM gelten:

- [ ] PHP läuft mit korrektem SAPI (apache2handler oder fpm-fcgi)
- [ ] Extensions `pdo_mysql`, `mbstring`, `xml` geladen
- [ ] php.ini Prod-Einstellungen aktiv
- [ ] `test.php` erreichbar, `phpinfo()` entfernt
- [ ] Request-Flow dokumentiert

```mermaid
flowchart LR
    K4([K4 Webserver]) --> K5([K5 PHP])
    K5 --> K6([K6 MariaDB])
    K6 --> K9([K9 CRUD-App])
```

---

## 5.11 Begriffe-Glossar (Referenz)

| Begriff | Erklärung |
|---|---|
| **mod_php** | Apache-Modul – PHP im Apache-Prozess |
| **PHP-FPM** | FastCGI Process Manager – PHP als eigener Dienst |
| **FastCGI** | Schnittstelle zwischen Webserver und App-Runtime |
| **SAPI** | Server API – wie PHP an den Webserver angebunden ist |
| **php.ini** | Hauptkonfigurationsdatei für PHP |
| **conf.d** | Verzeichnis mit zusätzlichen .ini-Snippets |
| **Extension** | Erweiterungsmodul (pdo_mysql, mbstring) |
| **Pool** | Gruppe von FPM-Worker-Prozessen (`www`) |
| **Unix-Socket** | lokale IPC – NGINX ↔ FPM ohne TCP |
| **display_errors** | Fehler im Browser (Dev: On, Prod: Off) |
| **PDO** | PHP Data Objects – DB-Abstraktionsschicht |

---

## Kurzübungen

{{ task(file="tasks/tag5_01.yaml") }}

{{ task(file="tasks/tag5_02.yaml") }}

{{ task(file="tasks/tag5_03.yaml") }}

---

## Workshop

{{ task(file="tasks/workshop_k5.yaml") }}
