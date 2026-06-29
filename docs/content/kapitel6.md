# Kapitel 6 – MariaDB/MySQL & Beispiel-Webapp

<div class="kurs-progress">
  <div class="step done"></div>
  <div class="step done"></div>
  <div class="step done"></div>
  <div class="step done"></div>
  <div class="step done"></div>
  <div class="step active"></div>
  <div class="step"></div>
  <div class="step"></div>
  <div class="step"></div>
  <div class="step"></div>
</div>

<div class="lernziele" markdown>
<h3>Was du in diesem Kapitel lernst</h3>

- Wie du **MariaDB** (oder MySQL) auf der Linux-VM installierst und absicherst
- Wie du Datenbank, Tabellen und einen **dedizierten DB-User** anlegst
- Wie du eine **PDO-Verbindung** aus PHP herstellst
- Welche Grundstruktur die **Beispiel-Webapp** (Artikel/Benutzer) hat
</div>

---

## So gehst du vor

1. Installiere MariaDB und führe `mysql_secure_installation` aus.
2. Lege Schema und DB-User an.
3. Teste die Verbindung aus PHP.
4. Bearbeite **Kurzübungen** und **Workshop**.

!!! info "Hinweis für Dozierende"
    Planen Sie **3 Unterrichtseinheiten** (à 45 Min.): (1) Installation & Absicherung, (2) Schema, Rechte & Testdaten, (3) PDO, SQL-Injection & Backups. Viele Teilnehmende kennen SQL aus der Anwendungsentwicklung – betonen Sie die **Admin-Perspektive**: Dienstverwaltung, Least Privilege, Backups und Netzwerkbindung. Live-Demo: absichtlich unsichere SQL-Abfrage zeigen, dann Prepared Statement – emotionaler Anker für spätere CRUD-Aufgaben (Kapitel 9).

---

## 6.1 MariaDB vs. MySQL – Kontext für Admins

Auf **Ubuntu Server** ist **MariaDB** der Standard-Ersatz für MySQL. Beide nutzen dieselbe Client-Syntax (`mysql`, SQL-Dialekt) und sind für dieses Modul **austauschbar**.

| Aspekt | MariaDB | MySQL (Oracle) |
|---|---|---|
| Herkunft | Fork von MySQL (2010) | Original, kommerziell |
| Ubuntu Default | `mariadb-server` | optional über Oracle-Repo |
| Syntax & PDO | weitgehend kompatibel | kompatibel |
| Lizenz | GPL | dual (GPL + kommerziell) |
| Socket/Pfad | `/run/mysqld/mysqld.sock` | identisch |
| Config | `/etc/mysql/mariadb.conf.d/` | `/etc/mysql/mysql.conf.d/` |

Für PHP-Anwendungen spielt der Unterschied praktisch keine Rolle: Der **PDO-Treiber** heißt `mysql:` – das gilt für MariaDB und MySQL gleichermaßen.

```mermaid
flowchart LR
    subgraph VM["Ubuntu VM"]
        P[PHP / PDO] -->|localhost:3306| M[(MariaDB)]
        M --> D[(Daten webapp)]
    end
    W[Webserver] --> P
    I([Internet]) -.->|kein direkter DB-Zugriff| M
```

!!! info "Hinweis für Dozierende"
    Erklären Sie den Begriff **RDBMS** kurz: MariaDB verwaltet relationale Daten in Tabellen, erzwingt Integrität über Primary Keys und Foreign Keys und läuft als **systemd-Dienst** im Hintergrund. Die Webapp ist Client – sie „spricht" SQL über TCP/3306 oder den Unix-Socket.

---

## 6.2 MariaDB installieren

### Paketinstallation und Dienststart

```bash
sudo apt update
sudo apt install mariadb-server mariadb-client -y
sudo systemctl enable --now mariadb
sudo systemctl status mariadb
```

| Pfad / Befehl | Bedeutung |
|---|---|
| `/etc/mysql/` | Hauptkonfigurationsverzeichnis |
| `/var/lib/mysql/` | Datendateien (Backups!) |
| `/var/log/mysql/` | Error-Log (falls aktiviert) |
| `sudo mysql` | Shell als root (auth via Unix-Socket) |
| `mysql -u webapp_user -p` | Shell als Anwendungsuser |

Nach der Installation lauscht MariaDB standardmäßig auf **127.0.0.1:3306** – genau das wollen wir für ein Labor: nur lokale Verbindungen von PHP auf derselben VM.

### Installation verifizieren

```bash
sudo mysql -e "SELECT VERSION();"
sudo ss -tlnp | grep 3306    # Erwartung: 127.0.0.1:3306
```

---

## 6.3 mysql_secure_installation – Basishärtung

Frische MariaDB-Installationen bringen **unsichere Defaults** mit: anonyme Benutzer, leeres root-Passwort (je nach Version), Test-Datenbank und theoretisch Remote-Root-Login. Das Skript `mysql_secure_installation` führt dich interaktiv durch die wichtigsten Schritte.

```bash
sudo mysql_secure_installation
```

### Empfohlene Antworten im Labor

| Frage | Empfohlene Antwort | Begründung |
|---|---|---|
| Root-Passwort setzen? | **Ja** – starkes Passwort | Schutz bei Kompromittierung der VM |
| Anonymous users entfernen? | **Ja** | Keine namenlosen Accounts |
| Remote root login verbieten? | **Ja** | root nur lokal über `sudo mysql` |
| Test-Datenbank entfernen? | **Ja** | `test`-DB hat keinen Produktivzweck |
| Privilegientabelle neu laden? | **Ja** | Änderungen sofort wirksam |

!!! warning "Root-Zugang unter Ubuntu"
    Auf aktuellen Ubuntu-Versionen authentifiziert sich `root` oft über den **Unix-Socket** (`sudo mysql`), nicht über ein Passwort. Das Skript kann trotzdem sinnvoll sein – es entfernt unsichere Accounts und die Test-DB. Dokumentieren Sie für Teilnehmende: **Produktions-Apps nutzen niemals root**, sondern dedizierte User mit Minimalrechten.

### Was das Skript im Hintergrund tut

```sql
-- Vereinfachte Darstellung der typischen Effekte:
DELETE FROM mysql.user WHERE User='';
DROP DATABASE IF EXISTS test;
DELETE FROM mysql.db WHERE Db='test' OR Db='test\\_%';
FLUSH PRIVILEGES;
```

Nach der Absicherung sollten nur noch definierte Benutzer mit expliziten Rechten existieren.

---

## 6.4 Schema für die Beispiel-Webapp

Die Beispiel-Webapp aus Kapitel 2/9 braucht zwei Kerntabellen: **users** (Authentifizierung, Rollen) und **articles** (Inhalte mit Autorenbezug). Das Schema ist bewusst schlank – genug für CRUD und RBAC, ohne Ablenkung durch Normalisierungsdetails.

### Datenbank und User anlegen

Speichere das folgende Skript als `/home/<user>/sql/schema.sql` oder führe es interaktiv aus:

```sql
CREATE DATABASE webapp
    CHARACTER SET utf8mb4
    COLLATE utf8mb4_unicode_ci;

CREATE USER 'webapp_user'@'localhost' IDENTIFIED BY 'StarkesPasswort!';
GRANT SELECT, INSERT, UPDATE, DELETE ON webapp.* TO 'webapp_user'@'localhost';
FLUSH PRIVILEGES;

USE webapp;

CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    username VARCHAR(50) NOT NULL UNIQUE,
    email VARCHAR(100) NOT NULL UNIQUE,
    password_hash VARCHAR(255) NOT NULL,
    role ENUM('admin', 'editor', 'viewer') NOT NULL DEFAULT 'viewer',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE articles (
    id INT AUTO_INCREMENT PRIMARY KEY,
    title VARCHAR(200) NOT NULL,
    content TEXT NOT NULL,
    author_id INT NOT NULL,
    published TINYINT(1) DEFAULT 0,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (author_id) REFERENCES users(id)
        ON DELETE RESTRICT
        ON UPDATE CASCADE
);
```

Ausführen:

```bash
sudo mysql < ~/sql/schema.sql
# oder interaktiv:
sudo mysql
# dann SQL einfügen
```

### Warum utf8mb4?

| Charset | Zeichen | Problem |
|---|---|---|
| `latin1` | Westeuropäisch, 1 Byte/Zeichen | Keine Emojis, eingeschränktes Unicode |
| `utf8` (MySQL) | max. 3 Byte/Zeichen | „Fake-UTF8" – keine Emojis |
| **`utf8mb4`** | volles Unicode, 4 Byte/Zeichen | Standard für moderne Webapps |

### ER-Diagramm

```mermaid
erDiagram
    users ||--o{ articles : schreibt
    users {
        int id PK
        string username UK
        string email UK
        string password_hash
        enum role
        timestamp created_at
    }
    articles {
        int id PK
        string title
        text content
        int author_id FK
        bool published
        timestamp created_at
    }
```

### Least Privilege – Rechte bewusst begrenzen

| Recht | webapp_user | root |
|---|---|---|
| SELECT, INSERT, UPDATE, DELETE auf `webapp.*` | ja | ja |
| CREATE/DROP TABLE | **nein** | ja |
| CREATE USER / GRANT | **nein** | ja |
| Zugriff auf andere DBs | **nein** | ja |

**Warum kein `GRANT ALL`?** Wird die PHP-Anwendung kompromittiert, kann ein Angreifer mit `ALL PRIVILEGES` Tabellen löschen, User anlegen oder andere Datenbanken lesen. Mit `SELECT, INSERT, UPDATE, DELETE` ist der Schaden auf die App-Daten begrenzt.

!!! info "Hinweis für Dozierende"
    Lassen Sie Teilnehmende testen: `mysql -u webapp_user -p` → `DROP TABLE users;` funktioniert **nicht** (fehlendes DROP-Recht). `DELETE FROM users;` schon – deshalb sind Backups und Transaktionen wichtig.

---

## 6.5 Testdaten einfügen

Für den Workshop und Kapitel 9 werden realistische Testdatensätze benötigt. Passwörter **niemals** im Klartext speichern – auch nicht in Testdaten.

```sql
USE webapp;

INSERT INTO users (username, email, password_hash, role) VALUES
('admin', 'admin@lab.local',
 '$2y$10$92IXUNpkjO0rOQ5byMi.Ye4oKoEa3Ro9llC/.og/at2.uheWG/igi', 'admin'),
('editor1', 'editor@lab.local',
 '$2y$10$92IXUNpkjO0rOQ5byMi.Ye4oKoEa3Ro9llC/.og/at2.uheWG/igi', 'editor');

INSERT INTO articles (title, content, author_id, published) VALUES
('Willkommen im Labor', 'Erster Artikel der Beispiel-Webapp.', 1, 1),
('Entwurf: Sicherheit', 'Noch nicht veröffentlicht.', 2, 0);
```

Der gezeigte Hash entspricht dem Wort `password` (nur für Labor!). In echten Projekten: `password_hash('deinPasswort', PASSWORD_DEFAULT)` in PHP erzeugen.

---

## 6.6 PDO-Verbindung aus PHP

**PDO** (PHP Data Objects) ist die standardisierte Datenbankschnittstelle in PHP. Sie unterstützt Prepared Statements, Exception-basierte Fehlerbehandlung und ist unabhängig vom konkreten DBMS (solange ein Treiber existiert).

### Konfiguration trennen – db.php

Datei `/var/www/webapp/config/db.php`:

```php
<?php
declare(strict_types=1);

return [
    'host' => 'localhost',
    'dbname' => 'webapp',
    'user' => 'webapp_user',
    'pass' => getenv('DB_PASS') ?: '',
    'charset' => 'utf8mb4',
];
```

Das Passwort kommt aus einer **Umgebungsvariable** – nicht hardcodiert im Quellcode (Details zu `.env` in Kapitel 7).

### Verbindungstest – db-test.php

Datei `/var/www/webapp/public/db-test.php`:

```php
<?php
declare(strict_types=1);

$config = require __DIR__ . '/../config/db.php';

$dsn = sprintf(
    'mysql:host=%s;dbname=%s;charset=%s',
    $config['host'],
    $config['dbname'],
    $config['charset']
);

try {
    $pdo = new PDO($dsn, $config['user'], $config['pass'], [
        PDO::ATTR_ERRMODE            => PDO::ERRMODE_EXCEPTION,
        PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,
        PDO::ATTR_EMULATE_PREPARES   => false,
    ]);

    $userCount = $pdo->query('SELECT COUNT(*) FROM users')->fetchColumn();
    $articleCount = $pdo->query('SELECT COUNT(*) FROM articles')->fetchColumn();

    echo "Verbindung OK – {$userCount} Benutzer, {$articleCount} Artikel";
} catch (PDOException $e) {
    error_log('DB-Fehler: ' . $e->getMessage());
    http_response_code(500);
    echo 'Datenbankfehler';
}
```

### Wichtige PDO-Optionen

| Option | Wert | Zweck |
|---|---|---|
| `PDO::ATTR_ERRMODE` | `PDO::ERRMODE_EXCEPTION` | Fehler als Exceptions – kein stilles Scheitern |
| `PDO::ATTR_DEFAULT_FETCH_MODE` | `PDO::FETCH_ASSOC` | Assoziative Arrays als Standard |
| `PDO::ATTR_EMULATE_PREPARES` | `false` | Echte Prepared Statements auf DB-Seite |

### Dateirechte und Webserver

```bash
sudo chown -R www-data:www-data /var/www/webapp
sudo chmod 640 /var/www/webapp/config/db.php
# .env (Kapitel 7): chmod 600, Owner www-data oder Deploy-User
```

Aufruf im Browser (nach Virtual Host in Kapitel 7): `http://webapp.lab.local/db-test.php`

!!! warning "db-test.php nach dem Test absichern"
    Testskripte gehören **nicht** dauerhaft in Produktion. Entweder löschen, per `.htaccess`/VHost sperren oder nur im Dev-Betrieb belassen. In Kapitel 8 lernst du, wie du sensible Pfade blockierst.

---

## 6.7 SQL-Injection – Angriff und Abwehr

**SQL-Injection** entsteht, wenn Benutzereingaben ungefiltert in SQL-Strings eingebaut werden. Der Angreifer kann die Abfrage umleiten, Daten auslesen oder löschen.

### Unsicher – String-Konkatenation

```php
// NIEMALS so:
$id = $_GET['id'];
$pdo->query("SELECT * FROM articles WHERE id = " . $id);
```

**Angriff:** `?id=1 OR 1=1` → alle Artikel. Schlimmer: `?id=1; DROP TABLE users;--` (je nach Rechten).

### Sicher – Prepared Statement

```php
$stmt = $pdo->prepare('SELECT * FROM articles WHERE id = ?');
$stmt->execute([(int) $_GET['id']]);
$article = $stmt->fetch();
```

Oder mit benannten Parametern:

```php
$stmt = $pdo->prepare('SELECT * FROM articles WHERE id = :id');
$stmt->execute(['id' => (int) $_GET['id']]);
```

```mermaid
sequenceDiagram
    participant B as Browser
    participant P as PHP
    participant D as MariaDB

    B->>P: GET /article?id=5
    P->>P: prepare("... WHERE id = ?")
    P->>D: execute([5])
    Note over P,D: Eingabe wird NICHT als SQL interpretiert
    D-->>P: 1 Datensatz
    P-->>B: HTML-Ausgabe
```

### Weitere Schutzmaßnahmen

| Maßnahme | Ebene | Beschreibung |
|---|---|---|
| Prepared Statements | Anwendung | Pflicht für alle User-Inputs |
| Least Privilege | DB | App-User ohne DROP/GRANT |
| Input-Validierung | Anwendung | Typ prüfen (`(int)`, Whitelist) |
| Keine DB-Fehler im Browser | Prod | `display_errors = Off`, nur Log |
| WAF (optional) | Infrastruktur | z. B. ModSecurity – Zusatzschicht |

!!! info "Hinweis für Dozierende"
    Zeigen Sie live in phpMyAdmin oder der Shell, was `1 OR 1=1` bewirkt – dann dieselbe Eingabe mit Prepared Statement. Viele verstehen das Konzept erst, wenn sie den Unterschied in der Ergebnismenge sehen.

---

## 6.8 Backups – Grundlagen für Admins

Datenbanken sind oft der **wertvollste Teil** eines Systems. Code liegt in Git – produktive Daten meist nicht. Backups gehören zur Admin-Verantwortung.

### Logischer Dump mit mysqldump

```bash
# Vollständiges Backup der webapp-DB:
sudo mysqldump -u root webapp > ~/backups/webapp_$(date +%Y%m%d).sql

# Mit Kompression:
sudo mysqldump -u root webapp | gzip > ~/backups/webapp_$(date +%Y%m%d).sql.gz
```

| Option | Bedeutung |
|---|---|
| `-u root` | Als root (über `sudo`, kein Passwort nötig) |
| `--single-transaction` | Konsistenter Dump bei InnoDB ohne Lock |
| `--routines --triggers` | Stored Procedures und Trigger mit sichern |

### Wiederherstellung testen!

Ein Backup, das nie restoret wurde, ist **wertlos**. Im Labor mindestens einmal:

```bash
sudo mysql -e "DROP DATABASE webapp;"
sudo mysql < ~/backups/webapp_20250629.sql
sudo mysql -e "SELECT COUNT(*) FROM webapp.users;"
```

### Backup-Strategie im Labor

| Aspekt | Empfehlung Labor | Produktion (Referenz) |
|---|---|---|
| Häufigkeit | vor größeren Änderungen | täglich automatisiert |
| Aufbewahrung | 3–5 Versionen | 30+ Tage, off-site |
| Speicherort | `/home/<user>/backups/` | separater Server / Object Storage |
| Verschlüsselung | optional | **Pflicht** bei personenbezogenen Daten |
| Restore-Test | einmal pro Modul | regelmäßig (z. B. monatlich) |

!!! warning "Backups außerhalb der VM"
    Liegen Backups nur auf derselben VM und die VM wird gelöscht, sind alle Daten verloren. Kopiere Dumps im Labor mindestens auf den **Windows-Host** (Shared Folder, SCP).

---

## 6.9 Häufige Probleme und Lösungen

| Symptom | Mögliche Ursache | Lösung |
|---|---|---|
| `Access denied for user 'webapp_user'` | Falsches Passwort / User nicht angelegt | GRANT + FLUSH PRIVILEGES prüfen; `.env`/`DB_PASS` |
| `Can't connect to MySQL server` | MariaDB nicht gestartet | `sudo systemctl start mariadb` |
| `Unknown database 'webapp'` | Schema nicht importiert | `schema.sql` erneut ausführen |
| PDO: `could not find driver` | PHP-Extension fehlt | `sudo apt install php-mysql` + Webserver/PHP-FPM neu starten |
| `SQLSTATE[HY000] [2002]` Connection refused | Falscher Host/Port | `localhost` vs. `127.0.0.1`; Socket prüfen |
| FK-Fehler beim INSERT | `author_id` existiert nicht | Erst User, dann Artikel einfügen |
| Charset-Probleme (???) | Tabelle nicht utf8mb4 | `ALTER TABLE ... CONVERT TO CHARACTER SET utf8mb4` |
| `mysqldump: Got error` | Keine Rechte | Als root oder User mit SELECT-Recht dumpen |

---

## Kurzübungen

{{ task(file="tasks/tag6_01.yaml") }}

{{ task(file="tasks/tag6_02.yaml") }}

{{ task(file="tasks/tag6_03.yaml") }}

---

## Workshop

{{ task(file="tasks/workshop_k6.yaml") }}
