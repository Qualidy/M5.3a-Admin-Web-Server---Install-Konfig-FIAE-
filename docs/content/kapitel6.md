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

---

## 6.1 MariaDB installieren

```bash
sudo apt install mariadb-server -y
sudo systemctl enable --now mariadb
sudo mysql_secure_installation
```

Empfohlene Antworten bei der Absicherung:

- Root-Passwort setzen: **Ja**
- Anonymous users entfernen: **Ja**
- Remote root login verbieten: **Ja**
- Test-Datenbank entfernen: **Ja**
- Privilegientabelle neu laden: **Ja**

---

## 6.2 Schema für die Beispiel-Webapp

```sql
CREATE DATABASE webapp CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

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
);
```

```mermaid
erDiagram
    users ||--o{ articles : schreibt
    users {
        int id PK
        string username
        string role
    }
    articles {
        int id PK
        string title
        int author_id FK
        bool published
    }
```

---

## 6.3 PDO-Verbindung aus PHP

`/var/www/html/config/db.php`:

```php
<?php
return [
    'host' => 'localhost',
    'dbname' => 'webapp',
    'user' => 'webapp_user',
    'pass' => getenv('DB_PASS') ?: '',
    'charset' => 'utf8mb4',
];
```

`/var/www/html/public/db-test.php`:

```php
<?php
$config = require __DIR__ . '/../config/db.php';
$dsn = "mysql:host={$config['host']};dbname={$config['dbname']};charset={$config['charset']}";

try {
    $pdo = new PDO($dsn, $config['user'], $config['pass'], [
        PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION,
    ]);
    echo "Verbindung OK – " . $pdo->query('SELECT COUNT(*) FROM users')->fetchColumn() . " Benutzer";
} catch (PDOException $e) {
    error_log($e->getMessage());
    http_response_code(500);
    echo "Datenbankfehler";
}
```

!!! warning "Prepared Statements"
    Für alle SQL-Abfragen mit Benutzereingaben **immer Prepared Statements** nutzen – Schutz vor SQL-Injection.

---

## 6.4 Unterschied MariaDB vs. MySQL

| Aspekt | MariaDB | MySQL (Oracle) |
|---|---|---|
| Herkunft | Fork von MySQL | Original, kommerziell |
| Ubuntu Default | MariaDB | optional |
| Syntax | weitgehend kompatibel | kompatibel |
| Lizenz | GPL | dual (GPL + kommerziell) |

Für dieses Modul sind Befehle und PHP-PDO-Code **austauschbar**.

---

## Kurzübungen

{{ task(file="tasks/tag6_01.yaml") }}

{{ task(file="tasks/tag6_02.yaml") }}

{{ task(file="tasks/tag6_03.yaml") }}

---

## Workshop

{{ task(file="tasks/workshop_k6.yaml") }}
