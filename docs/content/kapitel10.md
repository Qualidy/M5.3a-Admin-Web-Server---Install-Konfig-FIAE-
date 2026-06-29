# Kapitel 10 – Deployment, Logs & Web-Dashboards

<div class="kurs-progress">
  <div class="step done"></div>
  <div class="step done"></div>
  <div class="step done"></div>
  <div class="step done"></div>
  <div class="step done"></div>
  <div class="step done"></div>
  <div class="step done"></div>
  <div class="step done"></div>
  <div class="step done"></div>
  <div class="step active"></div>
</div>

<div class="lernziele" markdown>
<h3>Was du in diesem Kapitel lernst</h3>

- Wie du die **Beispiel-Webapp** auf der Labor-VM deployst und testest
- Welche **Logs** du prüfst und wie du Fehler systematisch eingrenzt
- Wie du **Konnektivität** vom Host, Browser und zwischen Diensten verifizierst
- Wie **Plesk** und **CloudPanel** im Vergleich zu manueller Konfiguration einzuschätzen sind
</div>

---

## So gehst du vor

1. Deploye die Webapp auf die VM (Git, rsync oder SCP).
2. Führe einen **Deployment-Checklist**-Durchlauf aus.
3. Evaluiere Plesk/CloudPanel anhand der Kriterien unten.
4. Bearbeite **Kurzübungen** und den abschließenden **Workshop**.

---

## 10.1 Deployment auf die Labor-VM

**Typischer Ablauf:**

```bash
# Auf dem Host: Dateien übertragen
scp -r ./webapp/ benutzer@10.0.0.10:/var/www/webapp/

# Auf der VM: Rechte setzen
sudo chown -R www-data:www-data /var/www/webapp
sudo find /var/www/webapp -type d -exec chmod 755 {} \;
sudo find /var/www/webapp -type f -exec chmod 644 {} \;

# .env auf der VM anlegen (nicht aus Git!)
nano /var/www/webapp/.env
```

**Deployment-Checklist:**

| Schritt | Prüfung |
|---|---|
| Dateien übertragen | Projektstruktur vollständig |
| `.env` / Prod-Config | DB-Passwort, `APP_ENV=prod` |
| Virtual Host aktiv | `webapp.lab.local` erreichbar |
| PHP-Fehler | `display_errors=Off`, Log prüfen |
| DB-Migration | Tabellen vorhanden, Test-Query OK |
| UFW | 80/443 erlaubt |
| TLS | Zertifikat gültig (falls eingerichtet) |
| Admin-Login | CRUD funktioniert mit Test-Rollen |

---

## 10.2 Logs analysieren

| Log | Pfad | Inhalt |
|---|---|---|
| Apache Access | `/var/log/apache2/*-access.log` | Jede HTTP-Anfrage |
| Apache Error | `/var/log/apache2/*-error.log` | Server-/PHP-Fehler |
| NGINX Access/Error | `/var/log/nginx/` | analog |
| PHP-FPM | `/var/log/php8.3-fpm.log` | Pool-Fehler |
| MariaDB | `/var/log/mysql/error.log` | DB-Fehler |
| systemd | `journalctl -u apache2 -f` | Dienst-Events |

**Beispiel: Fehlerhafte Anfragen finden**

```bash
sudo grep " 500 " /var/log/apache2/webapp-access.log
sudo tail -50 /var/log/apache2/webapp-error.log
```

```mermaid
flowchart LR
    B([Browser 500]) --> W([Webserver Error-Log])
    W --> P([PHP Error-Log])
    P --> D([MariaDB Error-Log])
```

---

## 10.3 Konnektivität verifizieren

| Test | Befehl | Erwartung |
|---|---|---|
| Host → VM SSH | `ssh benutzer@10.0.0.10` | Login OK |
| Host → VM HTTP | `curl -I http://10.0.0.10` | HTTP 200/301 |
| Host → VM HTTPS | `curl -I https://webapp.lab.local` | HTTP 200, gültiges TLS |
| VM → DB | `mysql -u webapp_user -p webapp -e "SELECT 1"` | Ergebnis `1` |
| VM → Internet | `ping -c 3 8.8.8.8` | Antworten |
| Browser → Admin | Login + CRUD-Test | Alle Rollen korrekt |

---

## 10.4 Web-Dashboards: Plesk vs. CloudPanel

**Manuelle Konfiguration (dieses Modul)** vs. **Web-Dashboards**:

| Kriterium | Manuell (Apache/NGINX) | Plesk | CloudPanel |
|---|---|---|---|
| Lizenz | kostenlos | kommerziell (Lite optional) | Open Source |
| Zielgruppe | Admins, Lernende | Hosting-Provider, Agenturen | Single-VM, Self-Hosting |
| Domain/SSL | Certbot CLI | GUI-Wizard | GUI + Let's Encrypt |
| DB-User | SQL/CLI | GUI | GUI |
| Lernwert | hoch (Verständnis) | mittel | mittel |
| Single-VM-Lab | ideal | Overkill | gut geeignet |
| Produktions-Hosting | Standard | Enterprise-typisch | KMU/Self-Hosted |

**Exemplarische Dashboard-Aufgaben (falls installiert):**

1. **Domain anlegen** – DocumentRoot zuweisen
2. **SSL aktivieren** – Let's Encrypt per Klick
3. **DB-User erstellen** – Datenbank + Benutzer mit Rechten

!!! tip "Evaluation dokumentieren"
    Erstelle eine **Kurzmatrix** (max. 1 Seite): Wann würdest du manuell konfigurieren, wann Plesk, wann CloudPanel? Begründe mit Systemanforderungen und Einsatzzweck.

---

## 10.5 Modulabschluss – Gesamtarchitektur

```mermaid
flowchart TB
    subgraph Host["Windows + Hyper-V"]
        NAT[NAT-Switch 10.0.0.0/24]
    end
    subgraph VM["Linux Lab-VM"]
        UFW[UFW]
        WS[Apache/NGINX + TLS]
        PHP[PHP + Admin-CRUD]
        DB[MariaDB]
    end
    NAT --> UFW --> WS --> PHP --> DB
    DEV[XAMPP lokal] -.->|Dev/Prod-Trennung| VM
```

Du hast damit den vollständigen Weg abgedeckt: **lokal entwickeln**, **VM bereitstellen**, **Stack konfigurieren**, **absichern**, **Anwendung deployen** und **Betrieb prüfen**.

---

## Kurzübungen

{{ task(file="tasks/tag10_01.yaml") }}

{{ task(file="tasks/tag10_02.yaml") }}

{{ task(file="tasks/tag10_03.yaml") }}

---

## Workshop

{{ task(file="tasks/workshop_k10.yaml") }}
