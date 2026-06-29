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

- Den Unterschied zwischen **mod_php** (Apache) und **PHP-FPM** (NGINX/Apache)
- Wie du PHP installierst und an den Webserver anbindest
- Welche Einstellungen in `php.ini` für Produktion relevant sind
- Wie du die PHP-Integration mit `phpinfo()` und einem Skript testest
</div>

---

## So gehst du vor

1. Installiere PHP und benötigte Extensions.
2. Binde PHP an deinen gewählten Webserver an.
3. Passe `php.ini` für die Produktions-VM an.
4. Bearbeite **Kurzübungen** und **Workshop**.

---

## 5.1 mod_php mit Apache

```bash
sudo apt install php libapache2-mod-php php-mysql php-xml php-mbstring -y
sudo systemctl restart apache2
```

Apache lädt das Modul automatisch. PHP-Dateien in der DocumentRoot werden direkt ausgeführt.

**Test:** `/var/www/html/test.php`

```php
<?php
echo "PHP " . PHP_VERSION . " läuft auf Apache (mod_php)";
```

---

## 5.2 PHP-FPM mit NGINX

PHP-FPM (FastCGI Process Manager) läuft als **eigener Dienst** – NGINX leitet `.php`-Anfragen per FastCGI weiter.

```bash
sudo apt install php-fpm php-mysql php-xml php-mbstring -y
sudo systemctl enable --now php8.3-fpm
```

**Server Block** (`/etc/nginx/sites-available/default` – Auszug):

```nginx
server {
    listen 80;
    root /var/www/html;
    index index.php index.html;

    location ~ \.php$ {
        include snippets/fastcgi-php.conf;
        fastcgi_pass unix:/run/php/php8.3-fpm.sock;
    }
}
```

```bash
sudo nginx -t && sudo systemctl reload nginx
```

!!! info "PHP-FPM auch mit Apache"
    In Produktion wird PHP-FPM oft auch mit Apache per `proxy_fcgi` genutzt – bessere Prozessisolierung als mod_php. Für das Lab reicht mod_php bei Apache.

---

## 5.3 php.ini – wichtige Einstellungen

| Direktive | Entwicklung | Produktion (VM) |
|---|---|---|
| `display_errors` | On | **Off** |
| `log_errors` | On | **On** |
| `error_log` | Pfad setzen | `/var/log/php/error.log` |
| `upload_max_filesize` | 20M | nach Bedarf |
| `post_max_size` | 20M | nach Bedarf |
| `date.timezone` | Europe/Berlin | Europe/Berlin |

**Pfad zur aktiven php.ini finden:**

```bash
php --ini
```

Produktions-Overrides liegen oft in `/etc/php/8.3/fpm/conf.d/` (FPM) oder `/etc/php/8.3/apache2/conf.d/` (mod_php).

---

## 5.4 Architektur: Request-Flow

```mermaid
flowchart TB
    subgraph Apache_mod_php["Apache + mod_php"]
        A1[Client] --> A2[Apache-Prozess\nmit PHP-Modul]
        A2 --> A3[PHP-Skript ausführen]
    end
    subgraph NGINX_FPM["NGINX + PHP-FPM"]
        N1[Client] --> N2[NGINX]
        N2 -->|FastCGI| N3[PHP-FPM Pool]
        N3 --> N4[PHP-Skript ausführen]
    end
```

| Merkmal | mod_php | PHP-FPM |
|---|---|---|
| Prozessmodell | PHP im Apache-Worker | Separate PHP-Worker |
| Typischer Server | Apache | NGINX (auch Apache möglich) |
| Ressourcenisolierung | geringer | besser |
| Konfiguration | Apache-Module | Pool-Config (`www.conf`) |

---

## Kurzübungen

{{ task(file="tasks/tag5_01.yaml") }}

{{ task(file="tasks/tag5_02.yaml") }}

{{ task(file="tasks/tag5_03.yaml") }}

---

## Workshop

{{ task(file="tasks/workshop_k5.yaml") }}
