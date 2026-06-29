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

- Wie du **XAMPP** als lokale Entwicklungsumgebung einrichtest – auch **ohne Administratorrechte**
- Wo die **Dokumentwurzel** (`htdocs`) liegt und wie du PHP-Dateien testest
- Wie du Entwicklungs- und Produktionskonfiguration sauber trennst
- Welche Einstellungen in `php.ini` für die lokale Entwicklung sinnvoll sind
</div>

---

## So gehst du vor

1. Installiere XAMPP (oder nutze eine portable Variante) und starte Apache.
2. Lege eine Test-PHP-Datei in `htdocs` an und rufe sie im Browser auf.
3. Bearbeite die **Kurzübungen** und den **Workshop**.

---

## 2.1 XAMPP – lokaler All-in-One-Stack

**XAMPP** bündelt Apache, MariaDB/MySQL, PHP und phpMyAdmin für Windows, macOS und Linux. Ideal für schnelles Prototyping, bevor du auf die Linux-VM deployest.

| Komponente | Standard-Port | Zweck |
|---|---|---|
| Apache | 80 (oder 8080 ohne Admin) | Webserver |
| MariaDB/MySQL | 3306 | Datenbank |
| PHP | – | eingebunden in Apache (mod_php) |
| phpMyAdmin | über Apache | DB-Verwaltung im Browser |

!!! tip "Ohne Administratorrechte"
    Wenn du keine Adminrechte hast, konfiguriere Apache auf einen **User-Port** (z. B. **8080** oder **8888**). In `httpd.conf` änderst du `Listen 80` zu `Listen 8080` und rufst die Seite unter `http://localhost:8080` auf.

---

## 2.2 Dokumentwurzel und erste PHP-Seite

Die **Document Root** (Dokumentwurzel) ist das Verzeichnis, aus dem der Webserver Dateien ausliefert.

| Plattform | Typischer Pfad |
|---|---|
| XAMPP Windows | `C:\xampp\htdocs\` |
| XAMPP macOS | `/Applications/XAMPP/xamppfiles/htdocs/` |
| XAMPP Linux | `/opt/lampp/htdocs/` |

Erstelle `htdocs/info.php`:

```php
<?php
phpinfo();
```

Rufe `http://localhost:8080/info.php` auf. Die Ausgabe zeigt PHP-Version, geladene Extensions und den Pfad zur `php.ini`.

!!! warning "phpinfo() nur lokal"
    `phpinfo()` gibt sensible Systeminformationen preis. **Niemals** auf einem Produktionsserver öffentlich zugänglich lassen – nach dem Test löschen oder Zugriff sperren.

---

## 2.3 Entwicklungs- vs. Produktionskonfiguration trennen

| Einstellung | Entwicklung (php.ini) | Produktion |
|---|---|---|
| `display_errors` | `On` | `Off` |
| `error_reporting` | `E_ALL` | `E_ALL & ~E_DEPRECATED` |
| `log_errors` | `On` | `On` |
| DB-Host | `localhost` | VM-IP oder Socket |
| Debug-Modus | aktiv | deaktiviert |

**Empfohlene Struktur im Projekt:**

```
meine-webapp/
├── public/          ← DocumentRoot (nur öffentliche Dateien)
│   └── index.php
├── src/             ← PHP-Logik, Models, Controller
├── config/
│   ├── config.dev.php
│   └── config.prod.php   ← nicht in Git committen
└── .gitignore
```

In der Anwendung lädst du die passende Config je nach Umgebung:

```php
<?php
$env = getenv('APP_ENV') ?: 'dev';
$config = require __DIR__ . "/config/config.{$env}.php";
```

---

## 2.4 Lokale MariaDB/MySQL in XAMPP

1. Starte **MySQL/MariaDB** im XAMPP Control Panel.
2. Öffne **phpMyAdmin** (`http://localhost:8080/phpmyadmin`).
3. Lege eine Testdatenbank `webapp_dev` und einen Benutzer an.

```sql
CREATE DATABASE webapp_dev CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'webapp'@'localhost' IDENTIFIED BY 'dev_passwort';
GRANT ALL PRIVILEGES ON webapp_dev.* TO 'webapp'@'localhost';
FLUSH PRIVILEGES;
```

!!! info "Dev-Passwörter ≠ Prod-Passwörter"
    Einfache Passwörter sind in der Entwicklung okay – in der VM verwendest du **starke, einzigartige** Passwörter und einen dedizierten DB-User mit minimalen Rechten.

---

## Kurzübungen

{{ task(file="tasks/tag2_01.yaml") }}

{{ task(file="tasks/tag2_02.yaml") }}

{{ task(file="tasks/tag2_03.yaml") }}

---

## Workshop

{{ task(file="tasks/workshop_k2.yaml") }}
