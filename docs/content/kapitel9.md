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

- Wie du **TLS** mit **Let's Encrypt** und **Certbot** einrichtest
- Wie **Auto-Renewal** funktioniert und wie du es testest
- Wie du eine **PHP-Adminoberfläche** für CRUD (Artikel/Benutzer) entwirfst
- Wie **Rollen und Berechtigungen** (admin, editor, viewer) umgesetzt werden
</div>

---

## So gehst du vor

1. Richte TLS für deinen Virtual Host ein (Lab: ggf. selbstsigniert oder mit öffentlicher Testdomain).
2. Entwickle die CRUD-Oberfläche schrittweise.
3. Dokumentiere Architektur und Berechtigungsmatrix.
4. Bearbeite **Kurzübungen** und **Workshop**.

---

## 9.1 TLS mit Let's Encrypt und Certbot

**Voraussetzungen:**

- Domain zeigt auf die VM (im Lab: hosts-Eintrag reicht für HTTP-Test; Let's Encrypt braucht eine **öffentlich erreichbare** Domain oder DNS-Challenge)
- Port 80 und 443 in UFW freigegeben

```bash
sudo apt install certbot python3-certbot-apache -y
# oder: python3-certbot-nginx

sudo certbot --apache -d webapp.example.de
# Interaktiv: E-Mail, AGB, Redirect HTTP→HTTPS
```

**Auto-Renewal prüfen:**

```bash
sudo certbot renew --dry-run
systemctl list-timers | grep certbot
```

| Aspekt | Detail |
|---|---|
| Zertifikatslaufzeit | 90 Tage |
| Renewal | automatisch via systemd-Timer |
| Speicherort | `/etc/letsencrypt/live/<domain>/` |

!!! info "Lab ohne öffentliche Domain"
    Für reines NAT-Labor kannst du ein **selbstsigniertes Zertifikat** nutzen oder Let's Encrypt mit **DNS-Challenge** (z. B. Cloudflare). Dokumentiere, welche Variante du gewählt hast.

---

## 9.2 Architektur der Admin-Oberfläche

```mermaid
flowchart TB
    subgraph Frontend
        L[Login] --> D[Dashboard]
        D --> A[Artikel CRUD]
        D --> U[Benutzer CRUD]
    end
    subgraph Backend
        AUTH[Session / Auth]
        RBAC[Rollen-Check]
        PDO[PDO / Models]
    end
    A --> AUTH --> RBAC --> PDO
    U --> AUTH --> RBAC --> PDO
    PDO --> DB[(MariaDB)]
```

**Empfohlene Verzeichnisstruktur:**

```
/var/www/webapp/
├── public/
│   ├── index.php          ← Router / Front Controller
│   ├── login.php
│   └── assets/
├── src/
│   ├── Auth.php
│   ├── ArticleController.php
│   └── UserController.php
├── templates/
│   ├── layout.php
│   ├── articles/
│   └── users/
└── config/
```

---

## 9.3 Rollen & Berechtigungen

| Rolle | Artikel lesen | Artikel erstellen/bearbeiten | Artikel löschen | Benutzer verwalten |
|---|---|---|---|---|
| **viewer** | ✓ | ✗ | ✗ | ✗ |
| **editor** | ✓ | ✓ | ✓ (eigene) | ✗ |
| **admin** | ✓ | ✓ | ✓ (alle) | ✓ |

**Beispiel Berechtigungsprüfung:**

```php
<?php
function requireRole(string $minRole): void {
    $hierarchy = ['viewer' => 1, 'editor' => 2, 'admin' => 3];
    $userRole = $_SESSION['user']['role'] ?? 'viewer';
    if ($hierarchy[$userRole] < $hierarchy[$minRole]) {
        http_response_code(403);
        exit('Zugriff verweigert');
    }
}

// Vor Artikel-Löschung:
requireRole('editor');
```

**Passwörter:** immer mit `password_hash()` speichern und `password_verify()` prüfen.

---

## 9.4 CRUD – Artikel (Auszug)

**Liste (`ArticleController.php`):**

```php
<?php
$stmt = $pdo->query('SELECT a.id, a.title, u.username AS author FROM articles a JOIN users u ON a.author_id = u.id');
$articles = $stmt->fetchAll(PDO::FETCH_ASSOC);
```

**Erstellen (Prepared Statement):**

```php
<?php
$stmt = $pdo->prepare('INSERT INTO articles (title, content, author_id) VALUES (?, ?, ?)');
$stmt->execute([$title, $content, $_SESSION['user']['id']]);
```

!!! warning "CSRF-Schutz"
    Formulare für Create/Update/Delete sollten **CSRF-Tokens** enthalten – besonders in der Admin-Oberfläche.

---

## Kurzübungen

{{ task(file="tasks/tag9_01.yaml") }}

{{ task(file="tasks/tag9_02.yaml") }}

{{ task(file="tasks/tag9_03.yaml") }}

---

## Workshop

{{ task(file="tasks/workshop_k9.yaml") }}
