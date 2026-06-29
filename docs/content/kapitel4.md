# Kapitel 4 – Webserver installieren (Apache/NGINX)

<div class="kurs-progress">
  <div class="step done"></div>
  <div class="step done"></div>
  <div class="step done"></div>
  <div class="step active"></div>
  <div class="step"></div>
  <div class="step"></div>
  <div class="step"></div>
  <div class="step"></div>
  <div class="step"></div>
  <div class="step"></div>
</div>

<div class="lernziele" markdown>
<h3>Was du in diesem Kapitel lernst</h3>

- Wie du **Apache** oder **NGINX** auf einer Ubuntu-Linux-VM installierst
- Wie du Dienste mit **systemd** startest, aktivierst und den Status prüfst
- Wo sich Konfigurationsdateien und Logs befinden
- Wie du die Installation mit einer Testseite verifizierst
</div>

---

## So gehst du vor

1. Wähle **einen** Webserver (Apache **oder** NGINX) für dein Labor.
2. Installiere, starte und teste den Dienst.
3. Dokumentiere Pfade zu Config und Logs.
4. Bearbeite **Kurzübungen** und **Workshop**.

---

## 4.1 Apache installieren

```bash
sudo apt update
sudo apt install apache2 -y
sudo systemctl enable --now apache2
sudo systemctl status apache2
```

| Pfad | Inhalt |
|---|---|
| `/etc/apache2/` | Konfiguration |
| `/etc/apache2/sites-available/` | Virtual Hosts |
| `/var/www/html/` | Standard-DocumentRoot |
| `/var/log/apache2/` | Access- und Error-Log |

**Test vom Host:**

```bash
curl -I http://10.0.0.10
```

Erwartete Antwort: `HTTP/1.1 200 OK` und Server-Header `Apache`.

---

## 4.2 NGINX installieren

```bash
sudo apt update
sudo apt install nginx -y
sudo systemctl enable --now nginx
sudo systemctl status nginx
```

| Pfad | Inhalt |
|---|---|
| `/etc/nginx/` | Konfiguration |
| `/etc/nginx/sites-available/` | Server Blocks |
| `/var/www/html/` | Standard-DocumentRoot |
| `/var/log/nginx/` | Access- und Error-Log |

!!! warning "Nur einen Webserver gleichzeitig"
    Apache und NGINX binden standardmäßig beide Port **80**. Für das Labor reicht **eine** Installation. Willst du wechseln: Dienst stoppen und deaktivieren (`sudo systemctl stop apache2 && sudo systemctl disable apache2`).

---

## 4.3 systemd – Dienstverwaltung

| Befehl | Wirkung |
|---|---|
| `systemctl start apache2` | Dienst starten |
| `systemctl stop apache2` | Dienst stoppen |
| `systemctl restart apache2` | Neustart (Config neu laden) |
| `systemctl reload apache2` | Graceful Reload |
| `systemctl enable apache2` | Autostart beim Boot |
| `journalctl -u apache2 -f` | Live-Log des Dienstes |

**Konfiguration testen:**

=== "Apache"

    ```bash
    sudo apache2ctl configtest
    # Erwartung: Syntax OK
    ```

=== "NGINX"

    ```bash
    sudo nginx -t
    # Erwartung: syntax is ok / test is successful
    ```

---

## 4.4 Eigene Testseite anlegen

Erstelle `/var/www/html/lab-test.html`:

```html
<!DOCTYPE html>
<html lang="de">
<head><meta charset="utf-8"><title>Lab-Test</title></head>
<body><h1>Webserver läuft</h1><p>VM: web-lab-01</p></body>
</html>
```

Rufe `http://10.0.0.10/lab-test.html` auf. Prüfe anschließend das Access-Log:

```bash
sudo tail -f /var/log/apache2/access.log
# bzw. /var/log/nginx/access.log
```

---

## Kurzübungen

{{ task(file="tasks/tag4_01.yaml") }}

{{ task(file="tasks/tag4_02.yaml") }}

{{ task(file="tasks/tag4_03.yaml") }}

---

## Workshop

{{ task(file="tasks/workshop_k4.yaml") }}
