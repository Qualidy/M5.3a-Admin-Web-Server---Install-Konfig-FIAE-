# Kapitel 1 – Web-Server-Grundlagen & Stack-Architektur

<div class="kurs-progress">
  <div class="step active"></div>
  <div class="step"></div>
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

- Wie das **World Wide Web** technisch funktioniert und welche Rolle HTTP, DNS und der Webserver spielen
- Wie eine **HTTP-Anfrage** vom Browser bis zur Antwort durch den Stack wandert
- Was **LAMP** und **LEMP** bedeuten, wann welcher Stack sinnvoll ist und wie die Komponenten zusammenwirken
- Welche Unterschiede zwischen **Entwicklungs-** und **Produktionsumgebung** bestehen und warum die Trennung Pflicht ist
- Welche Aufgaben du als Admin und Entwickler in diesem Modul übernimmst und wie die Kapitel 2–10 zusammenhängen
</div>

---

## So gehst du vor

1. Lies die Kapitelinhalte der Reihe nach – besonders Abschnitt 1.1 und 1.2 bilden das Fundament für alles Folgende.
2. Skizziere für dich den **Request-Flow** (Diagramm in 1.3) und präge dir die Begriffe **DocumentRoot**, **Virtual Host** und **Stack** ein.
3. Bearbeite die **Kurzübungen** von leicht nach schwer.
4. Arbeite die **Workshop-Aufgabe** durch: Sie ist dein persönlicher Architekturplan für das gesamte Modul.

!!! info "Hinweis für Dozierende"
    Kapitel 1 ist bewusst konzeptionell gehalten – **keine Installation**. Empfehlung: 90–120 Minuten Frontalunterricht mit Whiteboard (Request-Flow), danach Kurzübungen. Die Workshop-Aufgabe kann als Hausaufgabe oder Gruppenarbeit (2–3 Personen) dienen. Verknüpfe früh mit dem Praxisziel: „Am Ende deployen wir eine PHP-Admin-App auf einer Hyper-V-VM."

---

## 1.1 Das Web als System – Überblick

Wenn du im Browser eine Adresse wie `https://shop.example.de/produkte?id=42` aufrufst, passiert weit mehr, als „eine Datei geladen wird". Mehrere Schichten arbeiten zusammen:

```mermaid
flowchart LR
    A([Browser]) --> B([DNS-Auflösung])
    B --> C([TCP-Verbindung\nPort 443])
    C --> D([TLS-Handshake])
    D --> E([HTTP-Request])
    E --> F([Webserver])
    F --> G([PHP / App])
    G --> H([Datenbank])
    H --> G
    G --> F
    F --> A
```

**Schritt für Schritt erklärt:**

1. **DNS (Domain Name System):** Der Browser fragt: „Welche IP-Adresse gehört zu `shop.example.de`?" Ein DNS-Server antwortet z. B. mit `203.0.113.10`.
2. **TCP-Verbindung:** Der Browser baut eine Verbindung zum Server auf **Port 443** (HTTPS) oder **80** (HTTP) auf.
3. **TLS (bei HTTPS):** Client und Server verhandeln Verschlüsselung und prüfen das **Zertifikat** – erst danach fließen die eigentlichen Webdaten verschlüsselt.
4. **HTTP-Request:** Der Browser sendet eine strukturierte Nachricht, z. B. `GET /produkte?id=42 HTTP/1.1` plus Header (Host, User-Agent, Cookies …).
5. **Webserver:** Apache oder NGINX empfängt die Anfrage, entscheidet anhand des Hostnamens und Pfads, welche Site und welche Datei zuständig ist.
6. **Dynamische Verarbeitung:** Bei `.php`-Dateien wird PHP ausgeführt; PHP kann SQL-Abfragen an MariaDB senden.
7. **HTTP-Response:** Der Server antwortet mit Statuscode (z. B. 200), Headern und Body (HTML, JSON, Bild …).

!!! tip "Analogie für den Unterricht"
    Stell dir den Webserver als **Empfang eines Hotels** vor: Er nimmt die Anfrage entgegen, prüft den „Namen auf dem Zettel" (Virtual Host / Host-Header) und leitet den Gast entweder direkt ins Zimmer (statische Datei) oder zur richtigen Abteilung (PHP, API, Proxy).

---

## 1.2 HTTP – Anfragen, Antworten und Statuscodes

**HTTP (Hypertext Transfer Protocol)** ist ein textbasiertes Protokoll. Du musst nicht jedes Detail auswendig kennen – aber diese Bausteine sind im Alltag und in Logs ständig präsent.

### Aufbau einer URL

| Teil | Beispiel | Bedeutung |
|---|---|---|
| Schema | `https://` | Protokoll (HTTP vs. HTTPS) |
| Host | `shop.example.de` | Servername (Virtual Host!) |
| Port | `:443` (implizit bei HTTPS) | Netzwerk-Port |
| Pfad | `/produkte` | Ressource auf dem Server |
| Query | `?id=42&sort=asc` | Parameter für dynamische Seiten |

### Wichtige HTTP-Methoden

| Methode | Typische Verwendung | Idempotent? |
|---|---|---|
| **GET** | Seite abrufen, Daten lesen | Ja |
| **POST** | Formular absenden, Datensatz anlegen | Nein |
| **PUT/PATCH** | Datensatz aktualisieren (APIs) | Ja / Nein |
| **DELETE** | Datensatz löschen (APIs) | Ja |

In der **PHP-CRUD-Adminoberfläche** (Kapitel 9) nutzt du vor allem **GET** (Listen anzeigen, Formulare laden) und **POST** (Anlegen, Bearbeiten, Löschen bestätigen).

### Häufige HTTP-Statuscodes

| Code | Bedeutung | Typische Ursache |
|---|---|---|
| **200** | OK | Anfrage erfolgreich |
| **301/302** | Weiterleitung | HTTP→HTTPS, alte URL |
| **403** | Forbidden | Keine Berechtigung (Rollen-Check!) |
| **404** | Not Found | Falsche URL, fehlende Datei |
| **500** | Internal Server Error | PHP-Fehler, DB down, Config kaputt |

!!! warning "404 vs. 500 im Unterricht erklären"
    **404** = „Die Adresse existiert nicht" (Routing, Dateiname, VHost). **500** = „Der Server ist da, aber etwas ist intern kaputt" (PHP-Syntax, DB-Verbindung, fehlende Extension). In Kapitel 10 übst du bewusst beides und liest die passenden Logs.

### Request/Response im dynamischen Stack

```mermaid
sequenceDiagram
    participant B as Browser
    participant W as Webserver
    participant P as PHP
    participant D as MariaDB

    B->>W: GET /artikel.php?id=5
    Note over W: Virtual Host prüfen<br/>Datei in DocumentRoot suchen
    W->>P: Request weiterleiten (mod_php / FPM)
    P->>D: SELECT * FROM articles WHERE id = ?
    D-->>P: Ergebniszeile
    P-->>W: HTML generiert
    W-->>B: HTTP/1.1 200 OK + HTML-Body
```

---

## 1.3 Was macht ein Webserver konkret?

Ein **Webserver** (Apache HTTP Server, NGINX) ist ein Dienst (Daemon), der auf einem oder mehreren **Ports** lauscht und HTTP(S)-Anfragen bearbeitet. Er ist **nicht** dasselbe wie der physische „Server" (Rechner/VM) – der Begriff bezeichnet die **Software**.

**Typische Aufgaben:**

| Aufgabe | Erklärung | Beispiel |
|---|---|---|
| Statische Dateien ausliefern | Datei vom Dateisystem lesen und senden | `style.css`, `logo.png`, `index.html` |
| Dynamische Inhalte ausführen | Request an PHP (mod_php oder PHP-FPM) | `artikel.php`, `admin/index.php` |
| Virtual Hosts / Server Blocks | Mehrere Domains auf einer IP | `shop.example.de` und `blog.example.de` |
| TLS-Terminierung | HTTPS entschlüsseln/verschlüsseln | Zertifikat von Let's Encrypt |
| Reverse Proxy | Anfragen an Backend weiterleiten | NGINX → Node.js, PHP-FPM |
| Zugriffskontrolle | IP-Filter, Basic Auth, Dateisperren | `.env` blockieren |
| Logging | Jede Anfrage protokollieren | Access-Log, Error-Log |
| Kompression & Caching | Performance (optional) | gzip, Cache-Header |

### Apache vs. NGINX – ein ehrlicher Vergleich

| Kriterium | Apache | NGINX |
|---|---|---|
| Architektur | Prozess/Thread-Modell (MPM) | Event-basiert, wenig Speicher pro Verbindung |
| Konfiguration | `.conf`, Virtual Hosts, `.htaccess` möglich | Server Blocks, keine `.htaccess` |
| PHP (klassisch) | **mod_php** – PHP im Apache-Prozess | **PHP-FPM** über FastCGI |
| Verbreitung | Sehr verbreitet, Shared Hosting | Cloud, Container, High Traffic |
| Lernkurve | Viele Tutorials, viel Legacy | Schlank, „eine Aufgabe pro Block" |

!!! info "Entscheidung im Kurs"
    Teilnehmende wählen **einen** Webserver für das Labor und bleiben dabei. Beide Pfade führen zum gleichen Lernziel. Apache eignet sich gut, wenn XAMPP-Erfahrung mitgenommen werden soll (gleicher Hersteller-Denke). NGINX eignet sich, wenn der Fokus auf moderner PHP-FPM-Architektur liegt.

---

## 1.4 LAMP und LEMP – der klassische Web-Stack

Ein **Stack** ist die **Schichtenarchitektur** einer Webanwendung. Die Buchstaben sind Akronyme:

| Stack | Aufschlüsselung | Kurzbeschreibung |
|---|---|---|
| **LAMP** | **L**inux + **A**pache + **M**ariaDB/MySQL + **P**HP | Der „Klassiker" – Millionen WordPress-/PHP-Sites |
| **LEMP** | **L**inux + **E**ngine X (NGINX) + **M**ariaDB + **P**HP | Performance-orientiert, PHP fast immer über FPM |
| **WAMP/MAMP** | Windows/macOS statt Linux | Entwicklung lokal (XAMPP ist verwandt) |

```mermaid
flowchart TB
    subgraph Schichten["Schichtenmodell (produktionsnah)"]
        direction TB
        L1[Präsentation – Browser / HTML / CSS / JS]
        L2[Webserver – Apache oder NGINX]
        L3[Applikation – PHP, Sessions, CRUD-Logik]
        L4[Daten – MariaDB / MySQL]
        L5[Betriebssystem – Linux Ubuntu Server]
    end
    L1 --> L2 --> L3 --> L4
    L4 --> L5
```

### Rolle jeder Schicht

**Linux (Betriebssystem):** Stellt Prozesse, Dateisystem, Netzwerk, Paketverwaltung (`apt`) und Dienste (`systemd`) bereit. In diesem Modul läuft der produktionsnahe Stack auf **Ubuntu Server** in einer **Hyper-V-VM** (Kapitel 3).

**Webserver:** Nimmt HTTP entgegen, mappt URLs auf Dateien, leitet an PHP weiter, schreibt Logs. Konfiguration über Virtual Hosts (Apache) oder Server Blocks (NGINX) – Kapitel 4 und 7.

**PHP:** Serverseitige Programmiersprache. Generiert HTML, spricht mit der DB, verwaltet Sessions (Login). Anbindung über mod_php oder PHP-FPM – Kapitel 5.

**MariaDB/MySQL:** Relationale Datenbank für persistente Daten (Benutzer, Artikel). Eigener Dienst auf Port 3306 (nur localhost!) – Kapitel 6.

!!! tip "MariaDB vs. MySQL"
    Seit Ubuntu 20.04 ist **MariaDB** der Standard bei `apt install mariadb-server`. Für PHP-PDO und dieses Modul sind Syntax und Treiber (`php-mysql`) praktisch identisch. Erwähne kurz: MariaDB ist ein Open-Source-Fork, Oracle MySQL ist kommerziell mitgeliefert.

---

## 1.5 Entwicklung vs. Produktion – warum Trennung Pflicht ist

In der Praxis arbeitest du **mindestens** in zwei Welten:

| Aspekt | Entwicklung (lokal / XAMPP) | Staging (optional) | Produktion (Linux-VM / Hosting) |
|---|---|---|---|
| **Zweck** | Schnell coden, debuggen | Abnahme, Test | Echte Nutzer |
| **Webserver** | XAMPP-Apache, Port 8080 | wie Prod | Apache/NGINX, Port 80/443 |
| **PHP-Fehler** | `display_errors = On` | gemischt | **Off** – nur ins Log |
| **Datenbank** | `webapp_dev`, einfache Passwörter | anonymisierte Kopie | starker DB-User, echte Daten |
| **TLS** | meist HTTP | optional HTTPS | **HTTPS Pflicht** |
| **Secrets** | in `config.dev.php` OK | getrennt | `.env` auf Server, **nie in Git** |
| **Performance** | egal | Lasttest optional | relevant |
| **Rechte** | User-Port ohne Admin | sudo | least privilege, eigener Deploy-User |

**Typische Katastrophen ohne Trennung:**

- Debug-Ausgabe mit SQL-Fehlern und Pfaden landet beim Kunden (**Informationsleck**).
- Entwickler-DB-Passwort `123456` wird in Produktion übernommen.
- `phpinfo()` vergisst man auf dem Server – Angreifer sehen die komplette Konfiguration.
- `.env` mit Prod-Secrets wird committed und ist auf GitHub öffentlich.

**Best Practice – Konfiguration nach Umgebung:**

```
meine-webapp/
├── public/              ← einzige DocumentRoot (Prod + Dev)
├── src/
├── config/
│   ├── config.dev.php   ← kann ins Repo (ohne echte Prod-Secrets)
│   └── config.prod.php  ← Template ohne Passwörter, oder nur .env
├── .env.example         ← Vorlage für Team (ins Repo)
├── .env                 ← echte Secrets (in .gitignore!)
└── .gitignore
```

!!! warning "Niemals Prod-Zugangsdaten in Git"
    `.gitignore` muss mindestens enthalten: `.env`, `config.prod.local.php`, private Keys. Im Unterricht: Zeige bewusst ein `.env.example` mit Platzhaltern – das Team kopiert es lokal zu `.env`.

---

## 1.6 Deine Rolle in diesem Modul [AE]

Als Teilnehmende der Umschulung (Fachrichtung **Anwendungsentwicklung**) durchläufst du in M5.3a den kompletten Weg von der **lokalen Entwicklung** bis zum **betriebsnahen Deployment**. Du bist gleichzeitig **Entwickler** und **Administrator** – genau wie in vielen KMU, wo eine Person „die Webseite" und den Server mitbetreut.

| Rolle | Aufgaben in diesem Modul | Kapitel |
|---|---|---|
| **Entwickler** | PHP-App, CRUD, Login, Rollen | 2, 6, 9 |
| **Sysadmin** | VM, Webserver, PHP, DB, UFW, TLS | 3–5, 7, 8 |
| **DevOps-light** | Deploy, Logs, Konnektivität prüfen | 10 |
| **Architekt** | Stack wählen, Dev/Prod trennen, dokumentieren | 1, 7, 9 |
| **Evaluator** | Plesk/CloudPanel vs. manuell | 10 |

```mermaid
flowchart LR
    subgraph Dev["Entwicklung"]
        X[XAMPP lokal]
    end
    subgraph Prod["Produktion (Lab)"]
        HV[Hyper-V VM]
        WS[Webserver]
        PHP[PHP]
        DB[MariaDB]
        SEC[UFW + TLS]
        UI[CRUD-Admin]
    end
    X -.->|Deploy| HV
    HV --> WS --> PHP --> DB
    WS --> SEC
    PHP --> UI
```

### Roadmap durch alle 10 Kapitel

| Kapitel | Inhalt | Ergebnis |
|---|---|---|
| 1 | Grundlagen (dieses Kapitel) | Verständnis Stack & Architektur |
| 2 | XAMPP, lokale Dev | App lokal lauffähig |
| 3 | Hyper-V, NAT, VM | Linux-Server erreichbar |
| 4 | Apache/NGINX installieren | HTTP-Antwort „It works" |
| 5 | PHP anbinden | `test.php` zeigt Version |
| 6 | MariaDB, Schema | Tabellen users + articles |
| 7 | Virtual Hosts, .env | `webapp.lab.local` getrennt von Dev |
| 8 | UFW, Härtung | Nur 22, 80, 443 offen |
| 9 | TLS + CRUD-Admin | HTTPS + Login + Artikel/Benutzer |
| 10 | Deploy, Logs, Dashboards | Prod-Checkliste, Evaluation |

---

## 1.7 Hosting-Modelle – Einordnung für das Modul

Damit Teilnehmende verstehen, **wo** ihr späteres Wissen einsetzen, lohnt ein kurzer Überblick über typische Betriebsmodelle:

| Modell | Beschreibung | Wer administriert? | Beispiel |
|---|---|---|---|
| **Shared Hosting** | Viele Kunden auf einem Server, Panel (Plesk/cPanel) | Provider; Kunde nutzt GUI | Günstige WordPress-Hostings |
| **VPS / Cloud-VM** | Eigene virtuelle Maschine, root/sudo | Kunde oder Agentur | Hetzner Cloud, AWS EC2 |
| **Dedicated Server** | Physischer Rechner | Kunde / Rechenzentrum | Eigener Rack-Server |
| **Lokal / Lab (Hyper-V)** | VM im Unterricht, NAT | Du (Lernender) | Dieses Modul |

In **M5.3a** simulierst du ein **VPS-Szenario**: Du hast volle Kontrolle über Linux, installierst Dienste manuell und verstehst jeden Layer. Web-Dashboards (Plesk, CloudPanel – Kapitel 10) sind die **Alternative**, wenn Zeit oder Expertise fehlen – du sollst bewusst wählen können.

```mermaid
flowchart TB
    subgraph Manuell["Manuell (dieses Modul)"]
        M1[apt install] --> M2[Config-Dateien]
        M2 --> M3[systemctl + Logs]
    end
    subgraph Panel["Web-Dashboard"]
        P1[GUI-Klick] --> P2[Panel schreibt Config]
        P2 --> P3[Weniger sichtbare Details]
    end
```

!!! tip "Didaktischer Vergleich"
    Frage im Unterricht: „Was passiert unter der Haube, wenn ich in Plesk auf ‚SSL aktivieren‘ klicke?" – Antwort: im Grunde Certbot + Webserver-Config, genau das, was ihr in Kapitel 9 manuell macht.

---

## 1.8 Sessions und Cookies – Vorschau (Kapitel 9)

Für die **CRUD-Adminoberfläche** musst du verstehen, wie der Server „merkt", wer eingeloggt ist:

1. Nutzer sendet **POST** mit Benutzername + Passwort an `login.php`.
2. PHP prüft Credentials gegen die DB (`password_verify`).
3. Bei Erfolg: PHP startet eine **Session** (`session_start()`) und speichert z. B. `$_SESSION['user_id']` und `$_SESSION['role']`.
4. Der Server sendet ein **Session-Cookie** (`PHPSESSID`) an den Browser.
5. Bei jedem weiteren Request sendet der Browser das Cookie mit – PHP lädt die Session und kennt die Rolle (**RBAC**).

Ohne **HTTPS** (Kapitel 9) kann das Cookie mitgelesen werden (**Session Hijacking**). Deshalb: Admin-UI nur über TLS.

---

## 1.9 Typische Fehlerbilder – schon jetzt kennen

| Symptom | Wahrscheinliche Schicht | Erste Prüfung |
|---|---|---|
| „Seite nicht erreichbar" | Netzwerk / VM / Firewall | ping, SSH, UFW |
| **404 Not Found** | Webserver-Routing | URL, DocumentRoot, VHost |
| **403 Forbidden** | Rechte / Rollen | Dateirechte, RBAC |
| **500 Internal Server Error** | PHP / DB | Error-Log, PHP-Log |
| Leere weiße Seite | PHP (Fatal Error) | `display_errors` in Dev |
| „Zu langsam" | DB / PHP / Netz | Queries, Indizes (später) |

Diese Tabelle begleitet dich durch Kapitel 4–10. **Logs lesen** ist die wichtigste Admin-Fähigkeit.

---

## 1.10 Begriffe glossar (Referenz)

| Begriff | Erklärung |
|---|---|
| **DocumentRoot** | Verzeichnis, aus dem der Webserver Dateien für eine Site ausliefert |
| **Virtual Host (Apache)** | Konfigurationsblock für eine Domain auf demselben Server |
| **Server Block (NGINX)** | Entsprechendes Konzept bei NGINX |
| **mod_php** | Apache-Modul – PHP läuft im Apache-Prozess |
| **PHP-FPM** | PHP FastCGI Process Manager – PHP als eigener Dienst |
| **PDO** | PHP Data Objects – einheitliche DB-Schnittstelle |
| **CRUD** | Create, Read, Update, Delete |
| **TLS/HTTPS** | Verschlüsselte HTTP-Verbindung |
| **UFW** | Uncomplicated Firewall – Firewall-Frontend für Linux |
| **NAT** | Network Address Translation – VMs teilen IP des Hosts |

---

## Kurzübungen

{{ task(file="tasks/tag1_01.yaml") }}

{{ task(file="tasks/tag1_02.yaml") }}

{{ task(file="tasks/tag1_03.yaml") }}

---

## Workshop

{{ task(file="tasks/workshop_k1.yaml") }}
