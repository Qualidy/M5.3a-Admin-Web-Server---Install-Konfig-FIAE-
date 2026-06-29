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

- Wie du mit **Hyper-V** eine Linux-Labor-VM bereitstellst und an einen virtuellen Switch bindest
- Wie ein **NAT-Switch** mit **internem Subnetz** funktioniert und warum er für Schulungslabore ideal ist
- Wie du mit **Netplan** eine statische IP auf Ubuntu Server konfigurierst
- Wie du **SSH-Zugang** einrichtest (Passwort und Key), Konnektivität prüfst und typische Netzwerkprobleme löst
- Welche **Netzwerk-Grundlagen** (IP, Gateway, DNS, NAT) für Web-Server-Deployment in Kapitel 4–10 relevant sind
</div>

---

## So gehst du vor

1. Aktiviere **Hyper-V** auf dem Windows-Host (falls noch nicht geschehen) und plane dein Subnetz dokumentiert.
2. Erstelle den **NAT-Switch** per PowerShell und vergib dem Host die Gateway-IP.
3. Lege die **Ubuntu-Server-VM** an, installiere das Betriebssystem und konfiguriere **Netplan** mit statischer IP.
4. Installiere **openssh-server**, teste **Ping** und **SSH** vom Host zur VM.
5. Führe **System-Updates** durch und dokumentiere alle Netzwerkparameter – du brauchst sie in jedem folgenden Kapitel.
6. Bearbeite die **Kurzübungen** und den **Workshop**.

!!! info "Hinweis für Dozierende"
    Planen Sie **3–4 Unterrichtseinheiten** (à 45 Min.): (1) Hyper-V-Switch-Typen + NAT per Demo, (2) VM-Installation (Live oder vorgefertigtes Image), (3) Netplan + SSH-Keys, (4) Troubleshooting-Runde. Viele Teilnehmende kennen Hyper-V erst aus Windows-Server-Kursen – betonen Sie den Unterschied **Internal + NAT** vs. **External Switch**. Empfehlung: Feste IP **10.0.0.10** und Switch-Name **LabNAT** im Kurs vereinheitlichen, damit Peer-Hilfe funktioniert. Für Laptops ohne Hyper-V: VirtualBox-Alternative mit Host-Only-Adapter als Fallback dokumentieren.

---

## 3.1 Virtualisierung und Hyper-V – Überblick

**Virtualisierung** erlaubt es, mehrere Betriebssysteme auf einem physischen Rechner parallel zu betreiben. Jede **VM (Virtual Machine)** hat eigene virtuelle CPU, RAM, Festplatte und Netzwerkadapter – getrennt vom Host.

In diesem Modul nutzt du **Microsoft Hyper-V** auf Windows 10/11 Pro oder Windows Server als Host. Die **Linux-VM** wird dein produktionsnaher Webserver – Apache/NGINX, PHP und MariaDB laufen später ausschließlich dort.

```mermaid
flowchart TB
    subgraph Host["Windows-Host (Hyper-V)"]
        HV[Hyper-V Manager]
        NAT[NAT-Switch LabNAT\n10.0.0.1]
        HV --> NAT
    end
    subgraph VMs["Virtuelle Maschinen"]
        VM1[web-lab-01\nUbuntu Server\n10.0.0.10]
        VM2[optional: DB-VM\n10.0.0.11]
    end
  NAT --> VM1
  NAT --> VM2
  Host -->|Internet| WAN([Heimnetz / Internet])
```

### Hyper-V aktivieren (Windows)

1. **Windows-Features** öffnen: `optionalfeatures.exe` oder Einstellungen → Apps → Optionale Features → Weitere Windows-Features.
2. **Hyper-V** aktivieren (inkl. Plattform und Verwaltungstools).
3. Neustart durchführen.
4. **Hyper-V Manager** starten: `virtmgmt.msc`

!!! warning "Edition und Hardware"
    Hyper-V ist in **Windows Home** nicht verfügbar. Prüfen: `systeminfo` → Zeile „Hyper-V-Anforderungen". **SLAT** (Second Level Address Translation) muss vom Prozessor unterstützt werden. In Firmenumgebungen kann Hyper-V durch Gruppenrichtlinien gesperrt sein – früh mit IT abstimmen.

### Die drei Switch-Typen in Hyper-V

| Switch-Typ | VMs sichtbar im Heimnetz? | Internet für VMs? | Typischer Einsatz |
|---|---|---|---|
| **External** | Ja (eigene IP im LAN) | Ja | Produktion, wenn VM „echte" Netz-IP braucht |
| **Internal** | Nur Host ↔ VM | Nur wenn Host NAT/Routing einrichtet | **Labor (mit NAT)** |
| **Private** | Nein | Nein | Isolierte Testumgebung ohne Host-Zugang |

Für das Modul: **Internal Switch + NAT auf dem Host** – VMs sind vom Heimnetz isoliert, haben aber Internet für `apt update`.

---

## 3.2 Hyper-V NAT-Switch einrichten

Ein **NAT-Switch** (Network Address Translation) gibt den VMs ein **privates Subnetz**. Der Windows-Host fungiert als **Gateway** und leitet ausgehenden Traffic ins Internet; eingehende Verbindungen von außen sind standardmäßig nicht direkt an die VM geroutet.

```mermaid
flowchart LR
    VM([VM 10.0.0.10]) --> GW([Gateway 10.0.0.1\nHost vEthernet])
    GW --> NAT([Windows NAT\nLabNAT])
    NAT --> LAN([Physisches LAN\n192.168.x.x])
    LAN --> INT([Internet])
```

**Geplantes Labor-Subnetz (Kursstandard):**

| Parameter | Wert | Rolle |
|---|---|---|
| Subnetz | `10.0.0.0/24` | 254 nutzbare Host-Adressen |
| Host-Gateway | `10.0.0.1` | NAT-Gateway auf dem Windows-Host |
| Web-VM | `10.0.0.10` | Statische IP der Labor-VM |
| Optional DB-VM | `10.0.0.11` | Falls DB getrennt (später) |
| Switch-Name | `LabNAT` | Einheitlich im Kurs |

### Schritt-für-Schritt (PowerShell als Administrator)

**1. Virtuellen Switch anlegen (Internal):**

```powershell
New-VMSwitch -SwitchName "LabNAT" -SwitchType Internal
```

**2. Interne Schnittstelle finden:**

```powershell
Get-NetAdapter | Where-Object {$_.Name -like "*LabNAT*"}
```

Typischer Name: `vEthernet (LabNAT)` – InterfaceAlias für die nächsten Befehle notieren.

**3. IP-Adresse auf der Host-Schnittstelle setzen:**

```powershell
New-NetIPAddress -IPAddress 10.0.0.1 -PrefixLength 24 -InterfaceAlias "vEthernet (LabNAT)"
```

Falls die Adresse bereits existiert: `Get-NetIPAddress` prüfen oder vorher entfernen.

**4. NAT-Regel erstellen:**

```powershell
New-NetNat -Name LabNAT -InternalIPInterfaceAddressPrefix 10.0.0.0/24
```

**5. Verifizieren:**

```powershell
Get-VMSwitch
Get-NetNat
Get-NetIPAddress -InterfaceAlias "vEthernet (LabNAT)"
```

!!! info "Subnetz planen und dokumentieren"
    Dokumentiere **sofort** in deiner Netzwerk-Doku: Switch-Name, Subnetz, Host-IP, geplante VM-IP, DNS-Server. Diese Tabelle ist Pflicht-Deliverable im Workshop und wird in Kapitel 4–10 bei jeder `curl`- und `ssh`-Befehlszeile gebraucht.

!!! tip "NAT bereits vorhanden?"
    `New-NetNat` schlägt fehl, wenn `LabNAT` schon existiert. Prüfen mit `Get-NetNat`. Entfernen nur im Labor: `Remove-NetNat -Name LabNAT` – danach neu anlegen.

---

## 3.3 Linux-VM erstellen und Ubuntu installieren

### VM-Anlage im Hyper-V Manager

| Einstellung | Empfehlung | Begründung |
|---|---|---|
| Name | `web-lab-01` | Konsistent mit Workshop und Logs |
| Generation | **2** | UEFI, Secure Boot, bessere Performance |
| RAM | min. **2048 MB**, besser **4096 MB** | `apt upgrade` + Webserver + DB |
| Festplatte | **20–40 GB**, dynamisch | Ubuntu + Pakete + Logs |
| Netzwerkadapter | **LabNAT** | NAT-Switch aus 3.2 |
| ISO | Ubuntu Server **24.04 LTS** | LTS = Long Term Support, 5 Jahre Updates |

**Schritte im Hyper-V Manager:**

1. **Aktion** → **Neu** → **Virtuelle Maschine**.
2. Generation **2** wählen.
3. Speicher zuweisen (4096 MB empfohlen).
4. Netzwerk: virtuellen Switch **LabNAT** auswählen.
5. Virtuelle Festplatte erstellen (z. B. 30 GB, dynamisch).
6. Installation: Ubuntu Server ISO als „Startmedien" einbinden.
7. VM starten und Installer durchlaufen.

### Ubuntu Server Installation – Kerneinstellungen

| Installer-Schritt | Empfehlung |
|---|---|
| Sprache | Deutsch oder Englisch (englische Logs sind in der Admin-Praxis üblich) |
| Netzwerk | Zunächst DHCP OK – statische IP folgt per Netplan |
| Hostname | `web-lab-01` |
| Benutzer | z. B. `labadmin` – **kein** Root-Login per SSH |
| OpenSSH | **Installieren** (Häkchen im Installer) – spart Schritt in 3.5 |
| Zusätzliche Pakete | Keine (minimale Server-Installation) |

Nach der Installation: ISO aus den VM-Einstellungen **entfernen** (Boot-Reihenfolge), damit nicht erneut der Installer startet.

!!! info "Hinweis für Dozierende"
    Alternativ: **vorgefertigtes Base-Image** (nur SSH, ohne statische IP) verteilen – spart 30–45 Min. Installationszeit. Teilnehmende konfigurieren dann nur Netplan und SSH-Key. Image regelmäßig mit aktuellem Ubuntu LTS erneuern.

---

## 3.4 Statische IP mit Netplan

Ab Ubuntu 18.04 ist **Netplan** der Standard für Netzwerkkonfiguration. Dateien liegen unter `/etc/netplan/` im **YAML-Format** – falsche Einrückung führt zu Fehlern.

### Schnittstelle ermitteln

```bash
ip -br addr
```

Typische Namen: `eth0` (Hyper-V Generation 2), `enp0s1`, `ens33` – **nicht** blind `eth0` kopieren!

### Beispiel-Konfiguration `/etc/netplan/01-lab.yaml`

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
  eth0:
    addresses:
      - 10.0.0.10/24
    routes:
      - to: default
        via: 10.0.0.1
    nameservers:
      addresses:
        - 8.8.8.8
        - 1.1.1.1
```

**Wichtig:** YAML nutzt **Leerzeichen** (keine Tabs). `eth0` muss dem tatsächlichen Interface-Namen entsprechen.

### Anwenden und prüfen

```bash
sudo netplan generate
sudo netplan apply
ip addr show eth0
ip route show default
```

**Erwartung:**

- IP: `10.0.0.10/24`
- Default Gateway: `10.0.0.1` über `eth0`
- Vom Host: `ping 10.0.0.10` antwortet

### Netplan vs. alte Methoden

| Methode | Datei / Tool | Status auf Ubuntu Server |
|---|---|---|
| **Netplan** | `/etc/netplan/*.yaml` | **Standard** |
| ifupdown | `/etc/network/interfaces` | veraltet, nicht Standard |
| NetworkManager | `nmcli` | eher Desktop |

!!! warning "Cloud-Init Konflikte"
    Auf manchen Images existiert `50-cloud-init.yaml`. Statische IP dort **oder** in eigener Datei mit höherer Priorität (z. B. `01-lab.yaml`) – nicht doppelt konfigurieren. Bei Konflikt: Cloud-Init-Datei leeren oder deaktivieren (nur im Labor).

---

## 3.5 SSH-Zugang einrichten

**SSH (Secure Shell)** ist der Standardweg, um Linux-Server remote zu administrieren – Terminal, Dateitransfer (`scp`), später Deploy (Kapitel 10). Webserver-Konfiguration erfolgt praktisch **immer** per SSH, nicht in der VM-Konsole.

### SSH-Server installieren und aktivieren (falls nicht im Installer)

```bash
sudo apt update
sudo apt install openssh-server -y
sudo systemctl enable --now ssh
sudo systemctl status ssh
```

Standard-Port: **22**. Lauscht auf allen Interfaces (`0.0.0.0:22`).

### Erster Login vom Windows-Host (Passwort)

```powershell
ssh labadmin@10.0.0.10
```

Beim ersten Kontakt: Fingerprint bestätigen (`yes`). Passwort des Linux-Benutzers eingeben.

### SSH-Key-Login (empfohlen für Labor und Praxis)

**Auf dem Windows-Host (PowerShell oder OpenSSH-Client):**

```powershell
ssh-keygen -t ed25519 -f $env:USERPROFILE\.ssh\lab_vm -C "lab-web-vm"
```

**Public Key auf die VM kopieren:**

```powershell
type $env:USERPROFILE\.ssh\lab_vm.pub | ssh labadmin@10.0.0.10 "mkdir -p ~/.ssh && chmod 700 ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"
```

**Login mit Key:**

```powershell
ssh -i $env:USERPROFILE\.ssh\lab_vm labadmin@10.0.0.10
```

### SSH-Client-Konfiguration (optional, aber komfortabel)

Datei `C:\Users\<Name>\.ssh\config`:

```
Host web-lab
    HostName 10.0.0.10
    User labadmin
    IdentityFile ~/.ssh/lab_vm
```

Danach: `ssh web-lab`

| Authentifizierung | Vorteil | Nachteil |
|---|---|---|
| Passwort | Schnell für erste Tests | Brute-Force-Risiko, unhandlich |
| **SSH-Key** | Sicher, automatisierbar | Key-Verwaltung nötig |
| Key + Passwort | Zusätzliche Absicherung | Komplexer im Labor |

!!! tip "SSH-Key statt Passwort"
    Für das Labor und die Praxis empfiehlt sich ein **SSH-Key-Pair**. Passwort-Login kann später deaktiviert werden (`PasswordAuthentication no` in `/etc/ssh/sshd_config`) – **nur** wenn Key-Login getestet ist!

---

## 3.6 Konnektivität und Internet testen

Systematische Tests vom **Windows-Host** und **in der VM**:

### Vom Host zur VM

```powershell
ping 10.0.0.10
Test-NetConnection -ComputerName 10.0.0.10 -Port 22
ssh labadmin@10.0.0.10
```

### In der VM – Layer-Test

```bash
# Lokale IP
ip addr

# Gateway erreichbar?
ping -c 3 10.0.0.1

# DNS + Internet
ping -c 3 google.com
curl -I https://ubuntu.com
```

| Test | Erwartung | Wenn fehlgeschlagen |
|---|---|---|
| `ping 10.0.0.1` | Antwort vom Host | NAT/IP auf Host prüfen |
| `ping 10.0.0.10` vom Host | Antwort von VM | Netplan, Firewall (UFW später), Switch |
| `ping google.com` in VM | Antwort | DNS in Netplan, NAT auf Host |
| `ssh labadmin@10.0.0.10` | Shell-Login | sshd, Port 22, Credentials/Key |
| `curl -I http://10.0.0.10` | Später in K4: HTTP 200 | Webserver noch nicht installiert = normal |

```mermaid
sequenceDiagram
    participant H as Windows-Host
    participant G as Gateway 10.0.0.1
    participant V as VM 10.0.0.10
    participant I as Internet

    H->>V: ping / ssh (Layer 3)
    V->>G: ping Gateway
    G->>I: NAT ausgehend
    I-->>G: Antwort
    G-->>V: Antwort
```

---

## 3.7 System vorbereiten für Kapitel 4

Bevor Apache oder NGINX installiert werden, sollte die VM **sauber und aktuell** sein:

```bash
sudo apt update
sudo apt upgrade -y
sudo apt autoremove -y
```

**Checkliste:**

- [ ] Internetzugang in der VM (`ping google.com`)
- [ ] SSH vom Host funktioniert (Key oder Passwort)
- [ ] Statische IP `10.0.0.10` persistent nach Reboot
- [ ] Hostname dokumentiert (`web-lab-01`)
- [ ] System-Updates durchgeführt
- [ ] Netzwerk-Dokumentation vollständig (Tabelle Host, VM, Gateway, DNS, Switch)

```mermaid
flowchart TD
    A([Hyper-V NAT-Switch]) --> B([Linux-VM installiert])
    B --> C([Netplan statische IP])
    C --> D([SSH-Zugang])
    D --> E([apt update / upgrade])
    E --> F([Webserver installieren\nKapitel 4])
```

### Nützliche Diagnose-Befehle (Referenz)

| Befehl | Zweck |
|---|---|
| `ip -br addr` | Kurze Interface-Übersicht |
| `ip route` | Routing-Tabelle, Default Gateway |
| `resolvectl status` | DNS-Konfiguration |
| `ss -tlnp` | Lauschende Ports (sshd = 22) |
| `journalctl -u ssh -n 20` | SSH-Dienst-Logs |

---

## 3.8 Häufige Probleme und Lösungen

| Symptom | Mögliche Ursache | Lösung |
|---|---|---|
| VM hat keine IP | Netplan falsch, Interface-Name falsch | `ip -br addr`, YAML korrigieren, `netplan apply` |
| Host pingt VM nicht | Falsche IP, Switch nicht verbunden | VM-Einstellungen → Netzwerkadapter = LabNAT |
| VM pingt Gateway nicht | Host-IP 10.0.0.1 fehlt auf vEthernet | `New-NetIPAddress` wiederholen |
| VM pingt Internet nicht | NAT fehlt oder DNS falsch | `Get-NetNat`, nameservers in Netplan |
| SSH „Connection refused" | sshd nicht installiert/gestartet | `sudo systemctl start ssh` |
| SSH „Permission denied" | Falscher User/Key | `authorized_keys`, Rechte 600/700 |
| SSH hängt / timeout | Falsche IP, Firewall | IP prüfen, UFW später – im Lab meist aus |
| Nach Reboot andere IP | Cloud-Init überschreibt Netplan | `01-lab.yaml` Priorität, cloud-init anpassen |
| Hyper-V startet nicht | Home Edition, SLAT fehlt | Pro-Edition oder VirtualBox-Fallback |

!!! warning "Windows-Firewall auf dem Host"
    In seltenen Fällen blockiert die Windows-Firewall NAT oder ICMP zwischen Host und VM. Für das Labor: Regel für vEthernet (LabNAT) prüfen oder temporär testen mit deaktivierter Firewall – **nur im isolierten Labor**, nicht als Dauerlösung.

---

## 3.9 Begriffe-Glossar (Referenz)

| Begriff | Erklärung |
|---|---|
| **Hyper-V** | Microsoft-Hypervisor für VMs auf Windows |
| **NAT** | Network Address Translation – private IPs → öffentliche IP des Hosts |
| **Internal Switch** | Virtuelles LAN nur zwischen Host und VMs |
| **Gateway** | Router im Subnetz – hier der Host (`10.0.0.1`) |
| **Subnetz / Prefix** | `10.0.0.0/24` = 256 Adressen, 24 Bit Netzmaske |
| **Netplan** | YAML-basierte Netzwerkkonfiguration auf Ubuntu |
| **SSH** | Verschlüsseltes Remote-Login (Port 22) |
| **sshd** | SSH-Server-Daemon auf Linux |
| **authorized_keys** | Datei mit erlaubten Public Keys für Key-Login |
| **Default Route** | Pfad für Traffic außerhalb des lokalen Subnetzes |
| **DNS** | Auflösung von Hostnamen zu IP-Adressen |

---

## Kurzübungen

{{ task(file="tasks/tag3_01.yaml") }}

{{ task(file="tasks/tag3_02.yaml") }}

{{ task(file="tasks/tag3_03.yaml") }}

---

## Workshop

{{ task(file="tasks/workshop_k3.yaml") }}
