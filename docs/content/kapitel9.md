# Kapitel 9 – TLS & CRUD-Administrationsoberfläche

<div class="kurs-progress">
  <div class="step done"></div>
  <div class="step done"></div>
  <div class="step done"></div>
  <div class="step done"></div>
  <div class="step done"></div>
  <div class="step done"></div>
  <div class="step done"></div>
  <div class="step done"></div>
  <div class="step active"></div>
  <div class="step"></div>
</div>

<div class="lernziele" markdown>
<h3>Was du in diesem Kapitel lernst</h3>

- Wie **TLS/HTTPS** funktioniert und warum Verschlüsselung für Admin-Oberflächen Pflicht ist
- Wie du **Let's Encrypt** mit **Certbot** Schritt für Schritt einrichtest und Auto-Renewal testest
- Wie du im **Labor** mit **selbstsignierten Zertifikaten** arbeitest, wenn keine öffentliche Domain verfügbar ist
- Wie du eine **PHP-Adminoberfläche** für CRUD (Artikel/Benutzer) architektierst
- Wie **Sessions**, **RBAC**, **password_hash** und **CSRF-Schutz** zusammenwirken
</div>

---

## So gehst du vor

1. Vertiefe das **TLS-Verständnis** – ohne Theorie fehlt dir die Grundlage für Fehlersuche.
2. Richte TLS für deinen Virtual Host ein (Produktion: Let's Encrypt; Lab: selbstsigniert oder DNS-Challenge).
3. Entwickle die **CRUD-Oberfläche** schrittweise: Login → Dashboard → Artikel → Benutzer.
4. Dokumentiere **Architektur**, **Berechtigungsmatrix** und deine TLS-Variante.
5. Bearbeite **Kurzübungen** und **Workshop**.

!!! info "Hinweis für Dozierende"
    Planen Sie **3–4 Unterrichtseinheiten**: (1) TLS-Theorie + Browser-Warnungen erklären, (2) Certbot Live-Demo oder selbstsigniertes Lab-Zertifikat, (3) Auth/Session/RBAC in PHP, (4) CRUD-Implementierung mit CSRF. Viele Teilnehmende verwechseln HTTPS-Verschlüsselung mit Authentifizierung – beides explizit trennen.

---

## 9.1 TLS und HTTPS – Grundlagen

**HTTP** (Hypertext Transfer Protocol) überträgt Daten im Klartext. Jeder im Netzwerkweg – Router, Hotspot-Betreiber, Angreifer im gleichen WLAN – kann mitlesen. Für normale Blogseiten war das früher tolerierbar; für **Login-Formulare**, **Session-Cookies** und **Admin-Oberflächen** ist es inakzeptabel.

**HTTPS** ist HTTP über **TLS** (Transport Layer Security, früher SSL). TLS erfüllt drei zentrale Aufgaben:

| Eigenschaft | Was passiert? | Warum wichtig? |
|---|---|---|
| **Vertraulichkeit** | Daten werden verschlüsselt | Passwörter, Session-IDs und Inhalte sind nicht mitlesbar |
| **Integrität** | Manipulation wird erkannt | Angreifer können Antworten nicht unbemerkt verändern |
| **Authentizität** | Server identifiziert sich per Zertifikat | Browser prüft, ob der Server wirklich `webapp.example.de` ist |

```mermaid
sequenceDiagram
    participant B as Browser
    participant S as Webserver
    B->>S: ClientHello (TLS-Version, Cipher Suites)
    S->>B: ServerHello + Zertifikat + Public Key
    B->>B: Zertifikat prüfen (CA, Domain, Gültigkeit)
    B->>S: Session Key (verschlüsselt mit Public Key)
    Note over B,S: Ab jetzt: verschlüsselte HTTP-Kommunikation
    B->>S: GET /admin/login (HTTPS)
    S->>B: HTML Login-Formular
```

### TLS-Handshake in Alltagssprache

1. Der Browser bietet unterstützte **Verschlüsselungsverfahren** (Cipher Suites) an.
2. Der Server antwortet mit seinem **Zertifikat** – darin stehen Domain, Aussteller (CA) und der **öffentliche Schlüssel**.
3. Der Browser prüft: Ist die CA vertrauenswürdig? Stimmt die Domain? Ist das Zertifikat noch gültig?
4. Beide Seiten vereinbaren einen **Session Key** für symmetrische Verschlüsselung – schneller als asymmetrisch für große Datenmengen.
5. Ab jetzt läuft HTTP verschlüsselt über Port **443**.

!!! warning "HTTPS ≠ Benutzer-Authentifizierung"
    TLS schützt die **Transportebene**: niemand kann mitlesen. Es sagt **nicht**, ob der eingeloggte Benutzer ein Admin ist – das regeln **Sessions** und **RBAC** weiter unten in diesem Kapitel.

### Zertifikat, CA und Schlüsselpaar

| Begriff | Erklärung |
|---|---|
| **Private Key** | Geheim, liegt nur auf dem Server (`privkey.pem`). Niemals teilen oder committen. |
| **Public Key / Zertifikat** | Öffentlich, wird an Clients gesendet (`fullchain.pem`). |
| **CA (Certificate Authority)** | Stelle, die Zertifikate signiert und der Browser vertraut (Let's Encrypt, DigiCert, …) |
| **SAN (Subject Alternative Name)** | Zusätzliche Domains im Zertifikat (`-d www.example.de -d example.de`) |
| **Self-Signed** | Zertifikat ohne externe CA – Browser zeigt Warnung, im Lab OK |

**Typische Dateien unter `/etc/letsencrypt/live/<domain>/`:**

| Datei | Inhalt |
|---|---|
| `privkey.pem` | Private Key |
| `cert.pem` | Server-Zertifikat |
| `chain.pem` | Zwischenzertifikate |
| `fullchain.pem` | `cert.pem` + `chain.pem` – für Apache/NGINX |

---

## 9.2 Voraussetzungen für TLS in deinem Lab

Bevor du Certbot startest, müssen diese Punkte erfüllt sein (Kapitel 7 und 8):

| Voraussetzung | Prüfung |
|---|---|
| Virtual Host auf Port 80 aktiv | `curl -I http://webapp.lab.local` → 200/301 |
| UFW erlaubt 80 und 443 | `sudo ufw status` → `Apache Full` oder `Nginx Full` |
| DNS zeigt auf den Server | `dig +short webapp.example.de` → Server-IP |
| DocumentRoot erreichbar | Keine 403/404 auf der Domain |

**Lab-Szenarien:**

| Szenario | TLS-Variante | Hinweis |
|---|---|---|
| NAT-Labor, nur `webapp.lab.local` | **Selbstsigniert** | Browser-Warnung akzeptieren oder CA importieren |
| Öffentliche Testdomain (z. B. DuckDNS) | **Let's Encrypt HTTP-01** | Port 80 muss von außen erreichbar sein |
| Domain bei Cloudflare o. Ä. | **Let's Encrypt DNS-01** | Kein offener Port 80 nötig, API-Token erforderlich |
| Produktions-Hosting | **Let's Encrypt** + Auto-Renewal | Standardweg |

---

## 9.3 Let's Encrypt und ACME

**Let's Encrypt** ist eine kostenlose, automatisierte **Certificate Authority**. Zertifikate sind **90 Tage** gültig – deshalb ist **Auto-Renewal** Pflicht, kein Nice-to-have.

Die Kommunikation läuft über das **ACME-Protokoll** (Automatic Certificate Management Environment). Certbot ist der gängigste **ACME-Client** unter Linux.

### Validierungsmethoden

| Methode | Ablauf | Wann nutzen? |
|---|---|---|
| **HTTP-01** | Let's Encrypt ruft `http://domain/.well-known/acme-challenge/...` auf | Domain zeigt per DNS auf den Server, Port 80 offen |
| **DNS-01** | TXT-Record `_acme-challenge.domain` setzen | Lab hinter NAT, Wildcard-Zertifikate |
| **TLS-ALPN-01** | Spezieller TLS-Handshake auf Port 443 | Selten, spezielle Setups |

Für die meisten FIAE-Labore mit öffentlicher Testdomain reicht **HTTP-01** über Certbot.

---

## 9.4 Certbot – Schritt für Schritt (Apache)

### Installation

```bash
sudo apt update
sudo apt install certbot python3-certbot-apache -y
```

Für NGINX stattdessen: `python3-certbot-nginx`.

### Zertifikat anfordern (interaktiv)

```bash
sudo certbot --apache -d webapp.example.de
```

Certbot stellt nacheinander Fragen:

| Frage | Empfehlung | Begründung |
|---|---|---|
| E-Mail-Adresse | Deine echte Adresse | Ablauf-Warnungen und Sicherheitsmitteilungen |
| AGB akzeptieren | Ja | Pflicht |
| Newsletter | Nein (optional) | – |
| HTTP → HTTPS Redirect | **Ja (Option 2)** | Alle Besucher automatisch auf HTTPS |

**Was Certbot im Hintergrund tut:**

1. Apache-Konfiguration analysieren (`ServerName` finden).
2. ACME-Challenge unter `/.well-known/` bereitstellen.
3. Zertifikat von Let's Encrypt anfordern und speichern.
4. Virtual Host um `<VirtualHost *:443>` erweitern.
5. Optional: HTTP-Redirect einrichten.

### Ergebnis prüfen

```bash
# Zertifikat anzeigen
sudo certbot certificates

# HTTPS testen
curl -I https://webapp.example.de

# Ablaufdatum
echo | openssl s_client -connect webapp.example.de:443 -servername webapp.example.de 2>/dev/null | openssl x509 -noout -dates
```

Im Browser: Schloss-Symbol → Zertifikat gültig, Aussteller „Let's Encrypt".

### Certbot mit NGINX

```bash
sudo apt install certbot python3-certbot-nginx -y
sudo certbot --nginx -d webapp.example.de
```

Ablauf analog – Certbot passt den `server`-Block für Port 443 an.

### Mehrere Domains / SAN

```bash
sudo certbot --apache -d webapp.example.de -d www.webapp.example.de -d admin.webapp.example.de
```

Alle genannten Domains landen in **einem** Zertifikat (SAN-Zertifikat).

---

## 9.5 Auto-Renewal testen

Certbot installiert einen **systemd-Timer**, der zweimal täglich prüft, ob Zertifikate in den nächsten 30 Tagen ablaufen.

```bash
# Timer anzeigen
systemctl list-timers | grep certbot

# Renewal simulieren (ändert nichts)
sudo certbot renew --dry-run
```

Erwartete Ausgabe bei `--dry-run`: `Congratulations, all simulated renewals succeeded`.

| Aspekt | Detail |
|---|---|
| Zertifikatslaufzeit | 90 Tage |
| Renewal-Schwelle | ca. 30 Tage vor Ablauf |
| Konfiguration | `/etc/letsencrypt/renewal/<domain>.conf` |
| Nach Renewal | Webserver neu laden: `--deploy-hook "systemctl reload apache2"` |

!!! tip "Renewal schlägt fehl?"
    Häufige Ursachen: Port 80 blockiert, DNS geändert, Virtual Host gelöscht. Logs: `/var/log/letsencrypt/letsencrypt.log`.

---

## 9.6 Selbstsigniertes Zertifikat fürs Labor

Wenn deine VM nur über `webapp.lab.local` (hosts-Eintrag) erreichbar ist, kann Let's Encrypt per HTTP-01 **nicht** validieren. Für reines NAT-Labor ist ein **selbstsigniertes Zertifikat** die pragmatische Lösung.

### Zertifikat erzeugen

```bash
sudo mkdir -p /etc/ssl/webapp
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout /etc/ssl/webapp/privkey.pem \
  -out /etc/ssl/webapp/fullchain.pem \
  -subj "/CN=webapp.lab.local"
```

| Parameter | Bedeutung |
|---|---|
| `-x509` | Selbstsigniertes Zertifikat erzeugen |
| `-nodes` | Private Key ohne Passphrase (Server startet ohne Eingabe) |
| `-days 365` | Gültigkeit ein Jahr |
| `-newkey rsa:2048` | Neues RSA-Schlüsselpaar |
| `-subj "/CN=..."` | Common Name = Domain im Zertifikat |

### Apache – HTTPS Virtual Host

Datei `/etc/apache2/sites-available/webapp-ssl.conf`:

```apache
<VirtualHost *:443>
    ServerName webapp.lab.local
    DocumentRoot /var/www/webapp/public

    SSLEngine on
    SSLCertificateFile      /etc/ssl/webapp/fullchain.pem
    SSLCertificateKeyFile   /etc/ssl/webapp/privkey.pem

    <Directory /var/www/webapp/public>
        AllowOverride All
        Require all granted
    </Directory>

    ErrorLog ${APACHE_LOG_DIR}/webapp-ssl-error.log
    CustomLog ${APACHE_LOG_DIR}/webapp-ssl-access.log combined
</VirtualHost>
```

```bash
sudo a2enmod ssl
sudo a2ensite webapp-ssl.conf
sudo systemctl reload apache2
```

### NGINX – HTTPS Server Block

```nginx
server {
    listen 443 ssl;
    server_name webapp.lab.local;
    root /var/www/webapp/public;
    index index.php;

    ssl_certificate     /etc/ssl/webapp/fullchain.pem;
    ssl_certificate_key /etc/ssl/webapp/privkey.pem;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location ~ \.php$ {
        include snippets/fastcgi-php.conf;
        fastcgi_pass unix:/run/php/php8.3-fpm.sock;
    }
}
```

### Browser-Warnung

Der Browser zeigt „Nicht sicher" oder „Verbindung nicht privat" – **erwartetes Verhalten**. Optionen:

- **Lab:** Warnung bestätigen und fortfahren.
- **Fortgeschritten:** Zertifikat als vertrauenswürdige CA importieren (Windows: `certmgr.msc`).
- **Dokumentation:** Notiere in deinem Lab-Protokoll, warum die Warnung erscheint und dass kein echter CA-Trust vorliegt.

!!! info "Lab ohne öffentliche Domain"
    Alternativ: Let's Encrypt mit **DNS-Challenge** (z. B. Cloudflare API). Dann erhältst du ein „grünes Schloss" ohne Browser-Warnung – Aufwand höher, dokumentiere die gewählte Variante.

---

!!! tip "TLS-Härtung (optional)"
    Setze nach TLS-Aktivierung **HSTS**, **X-Content-Type-Options** und **X-Frame-Options** im SSL Virtual Host (Apache: `a2enmod headers`; NGINX: `add_header`). Schützt die Admin-UI vor Clickjacking und erzwingt HTTPS im Browser.

---

## 9.7 Architektur der Admin-Oberfläche

Die CRUD-Administrationsoberfläche ist das **Herzstück** der Beispiel-Webapp. Sie verwaltet Artikel und Benutzer und muss deshalb **immer über HTTPS** erreichbar sein.

```mermaid
flowchart TB
    subgraph Frontend["Browser / Templates"]
        L[login.php]
        D[Dashboard]
        A[Artikel CRUD]
        U[Benutzer CRUD]
    end
    subgraph Backend["PHP / src/"]
        AUTH[Session / Auth]
        RBAC[Rollen-Check]
        CSRF[CSRF-Validierung]
        CTRL[Controller]
        PDO[PDO / Repositories]
    end
    L --> AUTH
    D --> AUTH
    A --> AUTH --> RBAC --> CSRF --> CTRL --> PDO
    U --> AUTH --> RBAC --> CSRF --> CTRL --> PDO
    PDO --> DB[(MariaDB)]
```

### Empfohlene Verzeichnisstruktur

```
/var/www/webapp/
├── public/                    ← DocumentRoot (einziger öffentlicher Ordner)
│   ├── index.php              ← Router / Front Controller
│   ├── login.php
│   ├── logout.php
│   └── assets/
│       ├── css/admin.css
│       └── js/
├── src/
│   ├── Auth.php               ← Login, Session, requireLogin()
│   ├── Csrf.php               ← Token generieren & prüfen
│   ├── ArticleController.php
│   ├── UserController.php
│   └── ArticleRepository.php
├── templates/
│   ├── layout.php             ← Gemeinsames HTML-Gerüst
│   ├── login.php
│   ├── articles/
│   │   ├── list.php
│   │   ├── form.php
│   │   └── delete_confirm.php
│   └── users/
│       ├── list.php
│       └── form.php
├── config/
│   ├── db.php
│   └── app.php
├── sql/
│   └── schema.sql
└── .env                       ← Nicht in Git!
```

### Request-Flow (Front Controller)

`public/index.php` leitet Anfragen an Controller weiter:

```php
<?php
declare(strict_types=1);

session_start();

require_once __DIR__ . '/../src/Auth.php';
require_once __DIR__ . '/../src/Csrf.php';

$config = require __DIR__ . '/../config/db.php';
$dsn = "mysql:host={$config['host']};dbname={$config['dbname']};charset={$config['charset']}";
$pdo = new PDO($dsn, $config['user'], $config['pass'], [
    PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION,
    PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,
]);

Auth::requireLogin();

$route = $_GET['route'] ?? 'dashboard';

match ($route) {
    'articles'       => (new ArticleController($pdo))->list(),
    'articles/new'   => (new ArticleController($pdo))->create(),
    'articles/edit'  => (new ArticleController($pdo))->edit((int)($_GET['id'] ?? 0)),
    'users'          => (new UserController($pdo))->list(),
    default          => include __DIR__ . '/../templates/dashboard.php',
};
```

**Warum Front Controller?**

- Eine zentrale Stelle für Auth-Check und Routing.
- URLs bleiben übersichtlich: `index.php?route=articles`.
- Später erweiterbar (Middleware, besseres Routing).

---

## 9.8 Sessions und Authentifizierung

### Session-Lebenszyklus

```mermaid
sequenceDiagram
    participant U as Benutzer
    participant L as login.php
    participant S as Session (Server)
    participant D as Dashboard
    U->>L: POST username + password
    L->>L: password_verify()
    L->>S: session_regenerate_id(true)
    L->>S: $_SESSION['user'] = [...]
    U->>D: GET index.php (Cookie: PHPSESSID)
    D->>S: Session laden
    S->>D: user.id, user.role verfügbar
```

**Wichtige Regeln:**

| Regel | Umsetzung |
|---|---|
| Session-ID nach Login erneuern | `session_regenerate_id(true)` – Schutz vor Session Fixation |
| Cookie nur über HTTPS | `session.cookie_secure = 1` in php.ini (Prod) |
| HttpOnly | `session.cookie_httponly = 1` – kein Zugriff per JavaScript |
| Timeout | Session nach Inaktivität invalidieren (z. B. 30 Min.) |

### Auth.php – zentrale Authentifizierung

```php
<?php
declare(strict_types=1);

class Auth
{
    public static function login(PDO $pdo, string $username, string $password): bool
    {
        $stmt = $pdo->prepare('SELECT id, username, password_hash, role FROM users WHERE username = ?');
        $stmt->execute([$username]);
        $user = $stmt->fetch();

        if (!$user || !password_verify($password, $user['password_hash'])) {
            return false;
        }

        session_regenerate_id(true);
        $_SESSION['user'] = [
            'id'       => (int) $user['id'],
            'username' => $user['username'],
            'role'     => $user['role'],
        ];
        return true;
    }

    public static function requireLogin(): void
    {
        if (empty($_SESSION['user'])) {
            header('Location: /login.php');
            exit;
        }
    }

    public static function logout(): void
    {
        $_SESSION = [];
        if (ini_get('session.use_cookies')) {
            $p = session_get_cookie_params();
            setcookie(session_name(), '', time() - 42000, $p['path'], $p['domain'], $p['secure'], $p['httponly']);
        }
        session_destroy();
    }

    public static function user(): ?array
    {
        return $_SESSION['user'] ?? null;
    }
}
```

### login.php – Login-Formular

```php
<?php
declare(strict_types=1);

session_start();

if (!empty($_SESSION['user'])) {
    header('Location: /index.php');
    exit;
}

$error = '';
if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    $config = require __DIR__ . '/../config/db.php';
    $pdo = new PDO(/* ... */);

    if (Auth::login($pdo, $_POST['username'] ?? '', $_POST['password'] ?? '')) {
        header('Location: /index.php');
        exit;
    }
    $error = 'Benutzername oder Passwort ungültig.';
}

include __DIR__ . '/../templates/login.php';
```

Im Template **immer escapen**:

```php
<input type="text" name="username" value="<?= htmlspecialchars($_POST['username'] ?? '', ENT_QUOTES, 'UTF-8') ?>">
<?php if ($error): ?>
    <p class="error"><?= htmlspecialchars($error, ENT_QUOTES, 'UTF-8') ?></p>
<?php endif; ?>
```

---

## 9.9 Rollen & Berechtigungen (RBAC)

**RBAC** (Role-Based Access Control) ordnet Rechte **Rollen** zu, nicht einzelnen Benutzern. Drei Rollen reichen für die Beispiel-Webapp:

| Rolle | Artikel lesen | Artikel erstellen/bearbeiten | Artikel löschen | Benutzer verwalten |
|---|---|---|---|---|
| **viewer** | ✓ | ✗ | ✗ | ✗ |
| **editor** | ✓ | ✓ | ✓ (eigene) | ✗ |
| **admin** | ✓ | ✓ | ✓ (alle) | ✓ |

### Hierarchie-basierte Prüfung

```php
<?php
declare(strict_types=1);

function requireRole(string $minRole): void
{
    $hierarchy = ['viewer' => 1, 'editor' => 2, 'admin' => 3];
    $userRole = $_SESSION['user']['role'] ?? 'viewer';

    if (!isset($hierarchy[$userRole]) || $hierarchy[$userRole] < $hierarchy[$minRole]) {
        http_response_code(403);
        exit('Zugriff verweigert');
    }
}

// Vor Benutzer-Verwaltung:
requireRole('admin');

// Vor Artikel-Löschung:
requireRole('editor');
```

### Ressourcen-spezifische Prüfung (Editor darf nur eigene Artikel löschen)

```php
<?php
function canDeleteArticle(array $user, array $article): bool
{
    if ($user['role'] === 'admin') {
        return true;
    }
    if ($user['role'] === 'editor' && (int)$article['author_id'] === (int)$user['id']) {
        return true;
    }
    return false;
}

// Im Controller vor DELETE:
$article = $repo->findById($id);
if (!canDeleteArticle(Auth::user(), $article)) {
    http_response_code(403);
    exit('Keine Berechtigung zum Löschen dieses Artikels.');
}
```

### Navigation nach Rolle (Template)

```php
<?php $user = Auth::user(); ?>
<nav>
    <a href="?route=articles">Artikel</a>
    <?php if (in_array($user['role'], ['editor', 'admin'], true)): ?>
        <a href="?route=articles/new">Neuer Artikel</a>
    <?php endif; ?>
    <?php if ($user['role'] === 'admin'): ?>
        <a href="?route=users">Benutzer</a>
    <?php endif; ?>
</nav>
```

!!! warning "RBAC nie nur im Frontend"
    Versteckte Links reichen nicht – **jeder Controller** muss die Rolle serverseitig prüfen. Direktaufrufe per URL umgehen die Navigation.

---

## 9.10 Passwörter sicher speichern – password_hash

Passwörter werden **niemals** im Klartext gespeichert. PHP bietet dafür `password_hash()` und `password_verify()`.

### Benutzer anlegen (Admin-Funktion)

```php
<?php
$username = trim($_POST['username'] ?? '');
$email    = trim($_POST['email'] ?? '');
$password = $_POST['password'] ?? '';
$role     = $_POST['role'] ?? 'viewer';

// Rollen-Whitelist – niemals blind aus POST übernehmen ohne Prüfung
$allowedRoles = ['viewer', 'editor', 'admin'];
if (!in_array($role, $allowedRoles, true)) {
    $role = 'viewer';
}

$hash = password_hash($password, PASSWORD_DEFAULT);

$stmt = $pdo->prepare(
    'INSERT INTO users (username, email, password_hash, role) VALUES (?, ?, ?, ?)'
);
$stmt->execute([$username, $email, $hash, $role]);
```

| Aspekt | Detail |
|---|---|
| Algorithmus | `PASSWORD_DEFAULT` → derzeit bcrypt, kann sich mit PHP-Version ändern |
| Salt | Wird automatisch generiert und im Hash gespeichert |
| Speicherfeld | `VARCHAR(255)` – ausreichend für bcrypt/argon2 |
| Login-Prüfung | `password_verify($eingabe, $row['password_hash'])` |

**Was du niemals tun solltest:**

```php
// FALSCH – unsicher!
$hash = md5($password);
$hash = sha1($password);
$hash = crypt($password, 'fester_salt');
```

---

## 9.11 CSRF-Schutz

**CSRF** (Cross-Site Request Forgery): Ein Angreifer trickst den Browser eines eingeloggten Admins aus, damit dieser unwissentlich Aktionen ausführt (z. B. Benutzer löschen).

**Schutz:** Jedes state-changing Formular (POST, DELETE) enthält ein **geheimes Token**, das der Server bei der Session gespeichert hat.

### Csrf.php

```php
<?php
declare(strict_types=1);

class Csrf
{
    public static function token(): string
    {
        if (empty($_SESSION['csrf_token'])) {
            $_SESSION['csrf_token'] = bin2hex(random_bytes(32));
        }
        return $_SESSION['csrf_token'];
    }

    public static function field(): string
    {
        $token = htmlspecialchars(self::token(), ENT_QUOTES, 'UTF-8');
        return '<input type="hidden" name="csrf_token" value="' . $token . '">';
    }

    public static function validate(): void
    {
        $sent = $_POST['csrf_token'] ?? '';
        $expected = $_SESSION['csrf_token'] ?? '';
        if (!hash_equals($expected, $sent)) {
            http_response_code(403);
            exit('CSRF-Token ungültig');
        }
    }
}
```

### Im Formular und Controller

**Template** (`templates/articles/form.php`):

```php
<form method="post" action="?route=articles/save">
    <?= Csrf::field() ?>
    <input type="text" name="title" value="<?= htmlspecialchars($article['title'] ?? '', ENT_QUOTES, 'UTF-8') ?>">
    <textarea name="content"><?= htmlspecialchars($article['content'] ?? '', ENT_QUOTES, 'UTF-8') ?></textarea>
    <button type="submit">Speichern</button>
</form>
```

**Controller** (am Anfang jeder POST-Aktion):

```php
<?php
if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    Csrf::validate();
    requireRole('editor');
    // ... INSERT oder UPDATE
}
```

`hash_equals()` verhindert **Timing-Angriffe** beim Token-Vergleich.

---

## 9.12 CRUD – Artikel und Benutzer

### Artikel auflisten

```php
<?php
declare(strict_types=1);

class ArticleController
{
    public function __construct(private PDO $pdo) {}

    public function list(): void
    {
        requireRole('viewer');

        $stmt = $this->pdo->query(
            'SELECT a.id, a.title, a.published, a.created_at, u.username AS author
             FROM articles a
             JOIN users u ON a.author_id = u.id
             ORDER BY a.created_at DESC'
        );
        $articles = $stmt->fetchAll();
        include __DIR__ . '/../templates/articles/list.php';
    }
}
```

### Artikel erstellen

```php
<?php
public function create(): void
{
    requireRole('editor');

    if ($_SERVER['REQUEST_METHOD'] === 'POST') {
        Csrf::validate();

        $title   = trim($_POST['title'] ?? '');
        $content = trim($_POST['content'] ?? '');

        if ($title === '' || $content === '') {
            $error = 'Titel und Inhalt sind Pflichtfelder.';
        } else {
            $stmt = $this->pdo->prepare(
                'INSERT INTO articles (title, content, author_id, published) VALUES (?, ?, ?, 0)'
            );
            $stmt->execute([$title, $content, Auth::user()['id']]);
            header('Location: ?route=articles');
            exit;
        }
    }

    include __DIR__ . '/../templates/articles/form.php';
}
```

**Bearbeiten und Löschen** folgen dem gleichen Muster: zuerst `requireRole('editor')`, bei POST `Csrf::validate()`, Artikel laden, bei Editor prüfen ob `author_id === user.id`, dann `UPDATE` bzw. `DELETE` per Prepared Statement.

### Benutzer verwalten (nur Admin)

```php
<?php
requireRole('admin');
if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    Csrf::validate();
    $hash = password_hash($_POST['password'], PASSWORD_DEFAULT);
    $stmt = $pdo->prepare('INSERT INTO users (username, email, password_hash, role) VALUES (?, ?, ?, ?)');
    $stmt->execute([trim($_POST['username']), trim($_POST['email']), $hash, $_POST['role']]);
}
```

---

## Kurzübungen

{{ task(file="tasks/tag9_01.yaml") }}

{{ task(file="tasks/tag9_02.yaml") }}

{{ task(file="tasks/tag9_03.yaml") }}

---

## Workshop

{{ task(file="tasks/workshop_k9.yaml") }}
