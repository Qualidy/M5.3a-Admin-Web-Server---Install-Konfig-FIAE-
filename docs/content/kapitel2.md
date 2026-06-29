# Kapitel 2 – Entwicklungsumgebung (XAMPP & lokal)

<div class="kurs-progress">
  <div class="step done"></div>
  <div class="step active"></div>
  <div class="step"></div>
  <div class="step"></div>
  <div class="step"></div>
  <div class="step"></div>
  <div class="step"></div>
  <div class="step"></div>
  <div class="step"></div>
  <div class="step"></div>
</div>

<div class="lernziele" markdown>
<h3>Was du in diesem Kapitel lernst</h3>

- Warum eine **lokale Entwicklungsumgebung** vor dem Server-Deployment unverzichtbar ist
- Wie du **XAMPP** installierst, konfigurierst und **ohne Administratorrechte** betreibst
- Wo **DocumentRoot**, `php.ini` und MySQL-Konfiguration liegen und was du dort anpasst
- Wie du eine **Projektstruktur** anlegst, die später 1:1 auf die Linux-VM deploybar ist
- Wie du die lokale MariaDB für die Beispiel-Webapp vorbereitest
</div>

---

## So gehst du vor

1. Installiere XAMPP (oder nutze eine portable Installation) und starte Apache sowie MySQL.
2. Passe bei Bedarf den **Port** an (8080), lege die **Projektstruktur** an und teste PHP + DB.
3. Dokumentiere deine lokalen Pfade und Einstellungen – du brauchst sie beim Vergleich mit Prod (Kapitel 7).
4. Bearbeite die **Kurzübungen** und den **Workshop**.

!!! info "Hinweis für Dozierende"
    Planen Sie **2–3 Unterrichtseinheiten** (à 45 Min.): (1) Installation & Ports, (2) php.ini & Projektstruktur, (3) DB anlegen + PDO-Test. Viele Teilnehmende haben Windows-Laptops **ohne Adminrechte** – behandeln Sie Port 8080 als Standardpfad, nicht als Sonderfall. Live-Demo: `phpinfo()` zeigen, danach **sofort löschen** und erklären warum.

---

## 2.1 Warum lokal entwickeln?

Bevor du einen Webserver auf einer Linux-VM konfigurierst, entwickelst und testest du die Anwendung **lokal**. Das spart Zeit und vermeidet Fehler auf dem „echten" Server.

| Vorteil lokaler Entwicklung | Erklärung |
|---|---|
| **Schnelle Feedback-Schleife** | Datei speichern → Browser refresh – kein Deploy nötig |
| **Offline möglich** | Kein Internet/VM nötig zum Coden |
| **Kein Risiko für Prod** | Fehlerhafte SQL-Abfrage zerstört nur die Dev-DB |
| **Debugging** | Fehler direkt im Browser sichtbar (`display_errors`) |
| **Kostenlos** | XAMPP ist frei, läuft auf dem eigenen Rechner |

**Der typische Workflow in diesem Modul:**

```mermaid
flowchart LR
    A([Idee / Anforderung]) --> B([Lokal in XAMPP\nentwickeln & testen])
    B --> C([Git commit\nohne Secrets])
    C --> D([Deploy auf Linux-VM\nKapitel 10])
    D --> E([Prod-Test\nLogs prüfen])
    E -->|Bug| B
```

Die **gleiche Projektstruktur** (`public/`, `src/`, `config/`) soll lokal und auf der VM funktionieren – nur die Konfiguration (Pfade, Passwörter, Ports) unterscheidet sich.

---

## 2.2 XAMPP – Komponenten und Installation

**XAMPP** (Cross-Platform, Apache, MariaDB/MySQL, PHP, Perl) ist ein vorkonfiguriertes Paket für lokale Webentwicklung. Es ist **kein** Produktions-Setup – bewusst offen und einfach.

### Enthaltene Dienste

| Komponente | Standard-Port | Aufgabe |
|---|---|---|
| **Apache** | 80 (bzw. 8080) | Webserver, liefert PHP aus |
| **MariaDB/MySQL** | 3306 | Relationale Datenbank |
| **PHP** | – | Als **mod_php** in Apache eingebunden |
| **phpMyAdmin** | über Apache | Web-GUI für SQL (nur lokal!) |
| **FileZilla FTP** (optional) | 21 | Nicht für dieses Modul nötig |

### Installation (Windows)

1. Installer von [apachefriends.org](https://www.apachefriends.org/) laden (PHP-Version notieren, z. B. 8.2).
2. Installationspfad wählen – Standard: `C:\xampp\`.
3. Im **XAMPP Control Panel** Apache und MySQL starten (grüne Markierung).
4. Browser: `http://localhost/` – XAMPP-Startseite erscheint.

### Installation (macOS / Linux)

| Plattform | Pfad / Hinweis |
|---|---|
| macOS | `/Applications/XAMPP/` – ggf. `sudo` für Ports unter 1024 |
| Linux | `/opt/lampp/` – `sudo /opt/lampp/lampp start` |

!!! warning "XAMPP niemals produktiv exponieren"
    Standard-Passwörter, offene Ports und Debug-Einstellungen machen XAMPP **angreifbar**, wenn der Rechner im Netz erreichbar ist. Nur **localhost** nutzen, Firewall beachten, nach dem Arbeiten Dienste stoppen.

---

## 2.3 Apache ohne Administratorrechte – Port 8080

Unter Windows bindet Apache standardmäßig **Port 80**. Dafür sind oft **Administratorrechte** nötig – in Schulungsräumen und Firmen-Laptops häufig nicht verfügbar.

**Lösung:** Apache auf einen **hohen Port** (> 1024) umstellen, z. B. **8080** oder **8888**.

### Schritt-für-Schritt (Windows)

1. XAMPP Control Panel → Apache **Stop**.
2. Datei öffnen: `C:\xampp\apache\conf\httpd.conf`
3. Zeile suchen und ändern:

```apache
Listen 80
```

wird zu:

```apache
Listen 8080
```

4. Optional – ServerName anpassen (Kommentar entfernen):

```apache
ServerName localhost:8080
```

5. Apache **Start** – Browser: `http://localhost:8080/`

| Port | Admin nötig? | Typischer Konflikt |
|---|---|---|
| 80 | oft ja | IIS, Skype, andere Webserver |
| 443 | oft ja | HTTPS lokal selten nötig |
| 8080 | nein | andere Dev-Tools prüfen |
| 8888 | nein | Alternative |

!!! tip "Port-Konflikte debuggen"
    Wenn Apache nicht startet: Im Control Panel auf **Logs** klicken oder `error.log` in `C:\xampp\apache\logs\` lesen. Häufig: „Address already in use" → anderen Port wählen oder blockierenden Dienst beenden.

---

## 2.4 DocumentRoot und Projektstruktur

### Wo liegen die Webdateien?

Die **DocumentRoot** (Dokumentwurzel) ist das Verzeichnis, das Apache als „Wurzel" der Website behandelt. Alles **darunter** ist per URL erreichbar – deshalb nur `public/` als Root in echten Projekten.

| Plattform | Standard DocumentRoot |
|---|---|
| XAMPP Windows | `C:\xampp\htdocs\` |
| XAMPP macOS | `/Applications/XAMPP/xamppfiles/htdocs/` |
| XAMPP Linux | `/opt/lampp/htdocs/` |

### Empfohlene Projektstruktur (von Anfang an!)

Lege **nicht** alles flach in `htdocs/` ab, sondern strukturiert:

```
C:\xampp\htdocs\webapp\
├── public\                 ← DocumentRoot (später auch auf der VM!)
│   ├── index.php
│   ├── login.php
│   └── assets\
│       ├── css\
│       └── js\
├── src\
│   ├── Database.php
│   ├── Auth.php
│   └── ArticleRepository.php
├── templates\
│   ├── layout.php
│   └── articles\
├── config\
│   └── config.dev.php
├── sql\
│   └── schema.sql
├── .env.example
└── .gitignore
```

**Warum `public/` als DocumentRoot?**

- `src/`, `config/` und `.env` liegen **außerhalb** der URL-Reichweite.
- Auf der VM konfigurierst du den Virtual Host genau so (Kapitel 7).
- Entspricht dem **Front-Controller-Pattern** professioneller PHP-Apps.

### DocumentRoot in XAMPP anpassen (optional, fortgeschritten)

In `httpd.conf` oder einer Virtual-Host-Datei:

```apache
DocumentRoot "C:/xampp/htdocs/webapp/public"
<Directory "C:/xampp/htdocs/webapp/public">
    AllowOverride All
    Require all granted
</Directory>
```

Apache neu starten. Aufruf: `http://localhost:8080/` lädt `public/index.php`.

---

## 2.5 Erste PHP-Seite und php.ini

### Minimale Testdatei

Datei `public/index.php`:

```php
<?php
declare(strict_types=1);

echo '<h1>Dev-Umgebung OK</h1>';
echo '<p>PHP-Version: ' . PHP_VERSION . '</p>';
echo '<p>Document Root: ' . $_SERVER['DOCUMENT_ROOT'] . '</p>';
```

Aufruf: `http://localhost:8080/` (wenn DocumentRoot = `public/`).

### phpinfo() – nur kurz nutzen!

```php
<?php
phpinfo();
```

Die Ausgabe zeigt: geladene Extensions, `php.ini`-Pfad, Limits (`upload_max_filesize`, `memory_limit`). **Nach dem Test löschen** – nie committen, nie auf Prod lassen.

### php.ini finden und anpassen

| Plattform | Typischer Pfad |
|---|---|
| XAMPP Windows | `C:\xampp\php\php.ini` |
| Linux VM (später) | `/etc/php/8.x/apache2/php.ini` oder `.../fpm/php.ini` |

**Wichtige Entwicklungs-Einstellungen:**

```ini
display_errors = On
display_startup_errors = On
error_reporting = E_ALL
log_errors = On
date.timezone = Europe/Berlin
```

| Direktive | Dev | Prod (VM) | Bedeutung |
|---|---|---|---|
| `display_errors` | On | **Off** | Fehler im Browser anzeigen |
| `error_reporting` | E_ALL | E_ALL & ~E_DEPRECATED | Welche Fehlertypen melden |
| `log_errors` | On | On | In Logdatei schreiben |
| `max_execution_time` | 30 | 30 | Script-Timeout in Sekunden |
| `upload_max_filesize` | 20M | nach Bedarf | Max. Upload-Größe |
| `post_max_size` | 20M | nach Bedarf | Max. POST-Body |

!!! info "php.ini-Änderungen wirksam machen"
    Nach Bearbeitung der `php.ini`: **Apache in XAMPP neu starten** (PHP wird beim Start geladen). Ein Browser-Refresh reicht nicht.

---

## 2.6 Lokale MariaDB/MySQL einrichten

### Dienst starten

XAMPP Control Panel → **MySQL** → Start. Port **3306** muss frei sein.

### phpMyAdmin

URL: `http://localhost:8080/phpmyadmin/` (Port anpassen!)

Standard bei XAMPP: Benutzer `root`, Passwort **leer** (nur lokal akzeptabel!).

### Datenbank und User anlegen

**Variante A – phpMyAdmin:** Reiter „Datenbanken" → `webapp_dev` anlegen → Benutzer-Rechte vergeben.

**Variante B – SQL (empfohlen zum Lernen):**

```sql
CREATE DATABASE webapp_dev
    CHARACTER SET utf8mb4
    COLLATE utf8mb4_unicode_ci;

CREATE USER 'webapp'@'localhost' IDENTIFIED BY 'dev_passwort_123';
GRANT ALL PRIVILEGES ON webapp_dev.* TO 'webapp'@'localhost';
FLUSH PRIVILEGES;
```

**Warum utf8mb4?** Vollständiges Unicode inkl. Emojis – Standard für moderne Webapps.

### config.dev.php

Datei `config/config.dev.php`:

```php
<?php
return [
    'db' => [
        'host' => '127.0.0.1',
        'port' => 3306,
        'name' => 'webapp_dev',
        'user' => 'webapp',
        'pass' => 'dev_passwort_123',
        'charset' => 'utf8mb4',
    ],
    'app' => [
        'env' => 'dev',
        'debug' => true,
        'base_url' => 'http://localhost:8080',
    ],
];
```

### PDO-Verbindung testen

Datei `public/db-test.php`:

```php
<?php
declare(strict_types=1);

$config = require __DIR__ . '/../config/config.dev.php';
$db = $config['db'];

$dsn = sprintf(
    'mysql:host=%s;port=%d;dbname=%s;charset=%s',
    $db['host'],
    $db['port'],
    $db['name'],
    $db['charset']
);

try {
    $pdo = new PDO($dsn, $db['user'], $db['pass'], [
        PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION,
        PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,
    ]);
    echo 'Verbindung OK – Server: ' . $pdo->query('SELECT VERSION()')->fetchColumn();
} catch (PDOException $e) {
    echo 'Fehler: ' . htmlspecialchars($e->getMessage());
}
```

Erwartung im Browser: „Verbindung OK – Server: 10.x.x-MariaDB …"

---

## 2.7 Dev vs. Prod – was du jetzt schon richtig machst

| Thema | Jetzt (XAMPP Dev) | Später (Ubuntu VM) |
|---|---|---|
| DocumentRoot | `htdocs/webapp/public` | `/var/www/webapp/public` |
| URL | `http://localhost:8080` | `http://webapp.lab.local` |
| DB-Name | `webapp_dev` | `webapp` |
| DB-Passwort | einfach, dokumentiert | stark, nur in `.env` |
| Config-Datei | `config.dev.php` | `.env` + `config.prod.php` |
| Fehleranzeige | im Browser | nur Log |

Lege **`config.dev.php`** ruhig ins Git – **ohne** Passwörter, die du auch in Prod nutzt. Prod-Secrets kommen erst auf die VM (Kapitel 7/10).

---

## 2.8 Häufige Probleme und Lösungen

| Symptom | Mögliche Ursache | Lösung |
|---|---|---|
| Apache startet nicht | Port 80 belegt | Port 8080 in `httpd.conf` |
| Leere weiße Seite | PHP-Syntaxfehler, errors off | `display_errors` On, Log prüfen |
| „Access forbidden" | Falsche DocumentRoot/Rechte | `Require all granted`, Pfad prüfen |
| MySQL startet nicht | Port 3306 belegt | Anderen Dienst stoppen oder Port ändern |
| PDO connection refused | MySQL nicht gestartet | XAMPP MySQL starten |
| phpMyAdmin 404 | Falscher Port in URL | `:8080` ergänzen |

---

## Kurzübungen

{{ task(file="tasks/tag2_01.yaml") }}

{{ task(file="tasks/tag2_02.yaml") }}

{{ task(file="tasks/tag2_03.yaml") }}

---

## Workshop

{{ task(file="tasks/workshop_k2.yaml") }}
