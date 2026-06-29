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

- Wie HTTP-Anfragen und -Antworten funktionieren und welche Rolle der Webserver spielt
- Was **LAMP** und **LEMP** bedeuten und wie die Komponenten zusammenwirken
- Welche Unterschiede zwischen **Entwicklungs-** und **Produktionsumgebung** bestehen
- Welche Aufgaben du als Admin für Web-Server-Installation und -Konfiguration übernimmst
</div>

---

## So gehst du vor

1. Lies die Kapitelinhalte und verstehe den Aufbau eines typischen Web-Stacks.
2. Bearbeite die **Kurzübungen** der Reihe nach – von Grundlagen bis Experte.
3. Arbeite die **Workshop-Aufgabe** durch. Sie vertieft das Gelernte an einem zusammenhängenden Szenario.

---

## 1.1 Was macht ein Webserver?

Ein **Webserver** (Apache, NGINX) empfängt HTTP(S)-Anfragen von Clients (Browser, API-Clients) und liefert Antworten zurück – meist HTML, CSS, JavaScript, Bilder oder JSON.

```mermaid
sequenceDiagram
    participant B as Browser
    participant W as Webserver
    participant P as PHP
    participant D as MariaDB

    B->>W: GET /artikel.php
    W->>P: Request weiterleiten (mod_php / FPM)
    P->>D: SELECT * FROM artikel
    D-->>P: Ergebniszeilen
    P-->>W: HTML generiert
    W-->>B: HTTP 200 + HTML
```

**Typische Aufgaben des Webservers:**

| Aufgabe | Beispiel |
|---|---|
| Statische Dateien ausliefern | `index.html`, Bilder, CSS |
| Dynamische Inhalte an Backend weiterleiten | PHP über mod_php oder PHP-FPM |
| Virtual Hosts / Server Blocks | Mehrere Domains auf einem Server |
| TLS-Terminierung | HTTPS mit Zertifikat |
| Zugriffskontrolle | Verzeichnisschutz, IP-Filter |

---

## 1.2 LAMP und LEMP – der klassische Web-Stack

Für dynamische PHP-Webanwendungen mit relationaler Datenbank nutzt man einen **Stack** aus mehreren Komponenten:

| Stack | Komponenten | Typischer Einsatz |
|---|---|---|
| **LAMP** | **L**inux, **A**pache, **M**ariaDB/MySQL, **P**HP | Klassisch, weit verbreitet, mod_php möglich |
| **LEMP** | **L**inux, **N**GINX, **M**ariaDB/MySQL, **P**HP | Performance, PHP-FPM, Reverse Proxy |

```mermaid
flowchart TB
    subgraph LAMP["LAMP-Stack"]
        LA[Linux] --> AP[Apache + mod_php]
        AP --> MY[MariaDB/MySQL]
    end
    subgraph LEMP["LEMP-Stack"]
        LL[Linux] --> NG[NGINX + PHP-FPM]
        NG --> MM[MariaDB/MySQL]
    end
```

!!! info "Apache vs. NGINX – Kurzüberblick"
    **Apache** nutzt oft **mod_php** (PHP im Apache-Prozess) oder kann PHP-FPM per Proxy anbinden. Konfiguration erfolgt über `.conf`-Dateien und **Virtual Hosts**.

    **NGINX** ist ein schlanker, event-basierter Server. PHP wird typischerweise über **PHP-FPM** (FastCGI) angebunden. Konfiguration über **Server Blocks** (NGINX-Syntax).

    In diesem Kurs kannst du **einen** der beiden Webserver wählen – die Architekturprinzipien bleiben gleich.

---

## 1.3 Entwicklung vs. Produktion

Saubere Trennung der Umgebungen verhindert, dass Entwicklereinstellungen in der Produktion landen.

| Aspekt | Entwicklung (lokal / XAMPP) | Produktion (Linux-VM) |
|---|---|---|
| Webserver | Apache in XAMPP, Port 8080 | Apache/NGINX, Port 80/443 |
| PHP | Debug an, Fehler sichtbar | `display_errors=Off`, Logging |
| Datenbank | Lokale Test-DB, einfache Passwörter | Eigener DB-User, starke Passwörter |
| TLS | meist HTTP | HTTPS mit Let's Encrypt |
| Konfiguration | `php.ini` lokal, htdocs | Virtual Hosts, getrennte `.env` |
| Rechte | ohne Adminrechte möglich (User-Port) | root/sudo für Dienste, least privilege |

!!! warning "Niemals Prod-Zugangsdaten in Git"
    Datenbankpasswörter, API-Keys und TLS-Private Keys gehören in **Umgebungsvariablen** oder `.env`-Dateien, die **nicht** versioniert werden (`.gitignore`).

---

## 1.4 Deine Rolle als Admin [AE]

Als Teilnehmende der Umschulung (Fachrichtung **Anwendungsentwicklung**) übernimmst du in diesem Modul sowohl **Administrations-** als auch **Entwicklungsaufgaben**:

1. **Infrastruktur:** Linux-VM bereitstellen, Webserver installieren, Dienste starten
2. **Konfiguration:** Virtual Hosts, PHP, Datenbank anbinden
3. **Sicherheit:** Firewall, Härtung, TLS
4. **Anwendung:** PHP-CRUD-Oberfläche entwickeln und dokumentieren
5. **Betrieb:** Logs prüfen, Deployment, optional Web-Dashboard evaluieren

```mermaid
flowchart LR
    A([Hyper-V Lab-VM]) --> B([Webserver])
    B --> C([PHP])
    C --> D([MariaDB])
    B --> E([TLS / UFW])
    C --> F([CRUD-Admin-UI])
```

---

## Kurzübungen

{{ task(file="tasks/tag1_01.yaml") }}

{{ task(file="tasks/tag1_02.yaml") }}

{{ task(file="tasks/tag1_03.yaml") }}

---

## Workshop

{{ task(file="tasks/workshop_k1.yaml") }}
