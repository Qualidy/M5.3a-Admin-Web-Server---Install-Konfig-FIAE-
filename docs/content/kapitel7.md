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

---

## 7.1 Apache Virtual Host

Datei `/etc/apache2/sites-available/webapp.conf`:

```apache
<VirtualHost *:80>
    ServerName webapp.lab.local
    DocumentRoot /var/www/webapp/public

    <Directory /var/www/webapp/public>
        AllowOverride All
        Require all granted
    </Directory>

    ErrorLog ${APACHE_LOG_DIR}/webapp-error.log
    CustomLog ${APACHE_LOG_DIR}/webapp-access.log combined
</VirtualHost>
```

Aktivieren:

```bash
sudo a2ensite webapp.conf
sudo a2dissite 000-default.conf   # optional: Default deaktivieren
sudo systemctl reload apache2
```

---

## 7.2 NGINX Server Block

Datei `/etc/nginx/sites-available/webapp`:

```nginx
server {
    listen 80;
    server_name webapp.lab.local;
    root /var/www/webapp/public;
    index index.php index.html;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location ~ \.php$ {
        include snippets/fastcgi-php.conf;
        fastcgi_pass unix:/run/php/php8.3-fpm.sock;
    }

    access_log /var/log/nginx/webapp-access.log;
    error_log  /var/log/nginx/webapp-error.log;
}
```

```bash
sudo ln -s /etc/nginx/sites-available/webapp /etc/nginx/sites-enabled/
sudo nginx -t && sudo systemctl reload nginx
```

---

## 7.3 Lokale Hostnamen testen

**Auf dem Windows-Host** (`C:\Windows\System32\drivers\etc\hosts`):

```
10.0.0.10   webapp.lab.local
10.0.0.10   admin.webapp.lab.local
```

Im Browser: `http://webapp.lab.local`

!!! tip "Mehrere VHosts"
    Du kannst `admin.webapp.lab.local` auf ein separates DocumentRoot (`/var/www/webapp-admin/public`) zeigen – z. B. für die CRUD-Oberfläche aus Kapitel 9.

---

## 7.4 Dev vs. Prod – Konfigurationstrennung

| Ebene | Entwicklung (XAMPP) | Produktion (VM) |
|---|---|---|
| Hostname | `localhost:8080` | `webapp.lab.local` |
| DocumentRoot | `htdocs/webapp/public` | `/var/www/webapp/public` |
| Config-Datei | `config.dev.php` | `config.prod.php` + `.env` |
| DB-User | `webapp@localhost` (schwaches PW) | `webapp_user@localhost` (starkes PW) |
| Fehleranzeige | sichtbar | nur im Log |

**Beispiel `.env` auf der VM** (nicht in Git):

```
APP_ENV=prod
DB_PASS=StarkesPasswort!
```

Laden in PHP (z. B. mit `vlucas/phpdotenv` oder manuell):

```php
<?php
foreach (file(__DIR__ . '/../.env', FILE_IGNORE_NEW_LINES) as $line) {
    if (str_contains($line, '=')) {
        putenv(trim($line));
    }
}
```

---

## Kurzübungen

{{ task(file="tasks/tag7_01.yaml") }}

{{ task(file="tasks/tag7_02.yaml") }}

{{ task(file="tasks/tag7_03.yaml") }}

---

## Workshop

{{ task(file="tasks/workshop_k7.yaml") }}
