# Kapitel 3 – Hyper-V Labor-VM & Netzwerk

<div class="kurs-progress">
  <div class="step done"></div>
  <div class="step done"></div>
  <div class="step active"></div>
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

- Wie du mit **Hyper-V** eine Linux-Labor-VM bereitstellst
- Wie ein **NAT-Switch** mit **internem Subnetz** funktioniert
- Wie du SSH-Zugang einrichtest und die Konnektivität prüfst
- Welche Netzwerk-Grundlagen für Web-Server-Deployment relevant sind
</div>

---

## So gehst du vor

1. Richte den Hyper-V NAT-Switch und die VM ein.
2. Installiere eine Linux-Distribution (z. B. Ubuntu Server LTS).
3. Teste SSH und Ping vom Host zur VM.
4. Bearbeite **Kurzübungen** und **Workshop**.

---

## 3.1 Hyper-V NAT-Switch einrichten

Ein **NAT-Switch** erlaubt VMs Internetzugang über den Host, ohne dass die VM direkt im Heimnetz sichtbar ist – ideal für Labore.

```mermaid
flowchart LR
    H([Windows-Host\n192.168.1.x]) --> N([NAT-Switch\n10.0.0.0/24])
    N --> V1([Web-VM\n10.0.0.10])
    N --> V2([Optional: DB-VM\n10.0.0.11])
    H --> I([Internet])
```

**Schritte (PowerShell als Administrator):**

```powershell
# Virtuellen Switch anlegen
New-VMSwitch -SwitchName "LabNAT" -SwitchType Internal

# Interne Schnittstelle finden (z. B. vEthernet LabNAT)
Get-NetAdapter | Where-Object {$_.Name -like "*LabNAT*"}

# IP und NAT konfigurieren (Beispiel-Subnetz)
New-NetIPAddress -IPAddress 10.0.0.1 -PrefixLength 24 -InterfaceAlias "vEthernet (LabNAT)"
New-NetNat -Name LabNAT -InternalIPInterfaceAddressPrefix 10.0.0.0/24
```

!!! info "Subnetz planen"
    Dokumentiere dein Subnetz: Gateway **10.0.0.1** (Host), VM **10.0.0.10**, DNS optional über Host oder 8.8.8.8.

---

## 3.2 Linux-VM erstellen und konfigurieren

| Einstellung | Empfehlung |
|---|---|
| RAM | min. 2 GB (besser 4 GB) |
| Festplatte | 20–40 GB dynamisch |
| Netzwerkadapter | LabNAT-Switch |
| ISO | Ubuntu Server 24.04 LTS |

**Statische IP in der VM** (Netplan-Beispiel `/etc/netplan/01-lab.yaml`):

```yaml
network:
  version: 2
  ethernets:
    eth0:
      addresses: [10.0.0.10/24]
      routes:
        - to: default
          via: 10.0.0.1
      nameservers:
        addresses: [8.8.8.8, 1.1.1.1]
```

Anwenden: `sudo netplan apply`

---

## 3.3 SSH-Zugang und Konnektivität prüfen

**SSH-Server installieren (Ubuntu):**

```bash
sudo apt update
sudo apt install openssh-server -y
sudo systemctl enable --now ssh
```

**Vom Windows-Host testen:**

```powershell
ping 10.0.0.10
ssh benutzer@10.0.0.10
```

| Test | Erwartetes Ergebnis |
|---|---|
| `ping 10.0.0.10` | Antwort vom Host |
| `ssh benutzer@10.0.0.10` | Login-Shell |
| `curl -I http://10.0.0.10` | Später HTTP-Header (nach Webserver-Install) |

!!! tip "SSH-Key statt Passwort"
    Für das Labor empfiehlt sich ein **SSH-Key-Pair**: `ssh-keygen` auf dem Host, Public Key in `~/.ssh/authorized_keys` auf der VM.

---

## 3.4 Vorbereitung für Web-Server-Deployment

Bevor du Apache/NGINX installierst, sollte die VM:

- [ ] Internetzugang haben (`ping google.com`)
- [ ] per SSH erreichbar sein
- [ ] aktuelle Pakete haben (`sudo apt update && sudo apt upgrade`)
- [ ] Hostname und IP dokumentiert sein

```mermaid
flowchart TD
    A([Hyper-V NAT-Switch]) --> B([Linux-VM])
    B --> C([SSH-Zugang])
    C --> D([Paket-Updates])
    D --> E([Webserver installieren\nKapitel 4])
```

---

## Kurzübungen

{{ task(file="tasks/tag3_01.yaml") }}

{{ task(file="tasks/tag3_02.yaml") }}

{{ task(file="tasks/tag3_03.yaml") }}

---

## Workshop

{{ task(file="tasks/workshop_k3.yaml") }}
