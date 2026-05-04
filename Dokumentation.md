# M190

[TOC]

## 1.1

**Vorteile Virtualisierung:**
Bessere Hardwareauslastung, einfache Backups/Snapshots, schnelle Bereitstellung, Isolation der Systeme, geringere Hardwarekosten.

---

**Nachteile Virtualisierung:**
Komplexere Administration, Sicherheitsrisiko durch gemeinsame Hardware, Performance-Einbussen, Abhängigkeit vom Host-System.

---

**TCO (Total Cost of Ownership):**
Gesamtkosten eines Systems über die gesamte Lebensdauer: Anschaffung, Betrieb, Wartung, Energie, Personal.

---

**Weshalb sinken TCO mit Virtualisierung:**
Weniger physische Server nötig, weniger Strom- und Kühlungskosten, weniger Wartungsaufwand, günstigere Hardwarekosten.

---

**Server Konsolidierung:**
Mehrere physische Server werden auf weniger, leistungsstärkere Server zusammengefasst. Die Dienste laufen als VMs auf diesen Hosts.

---

**3 Virtualisierungsprodukte:**
1. VMware vSphere/ESXi
2. Microsoft Hyper-V
3. Oracle VirtualBox

---

**Bereits gearbeitet:**
Als KI habe ich nicht persönlich mit Produkten gearbeitet. Du kannst hier deine eigene Erfahrung eintragen (z.B. VirtualBox im Schulumfeld).

---

**LXC und OpenVZ:**
Beides sind Container-basierte Virtualisierungstechnologien unter Linux. Sie virtualisieren auf Betriebssystemebene (kein eigener Kernel pro Container), daher sehr leichtgewichtig und performant.

## 1.2

**1. CPU:**
- Viele Kerne (mehr VMs gleichzeitig)
- Virtualisierungssupport aktiviert (Intel VT-x / AMD-V)
- Hohe Taktfrequenz
- NUMA-Architektur beachten

---

**2. Memory:**
- So viel RAM wie möglich (RAM ist meist der Engpass)
- ECC-RAM (Fehlerkorrektur)
- Schnelle Taktfrequenz
- Genug für alle VMs + Hypervisor

---

**3. Festplattencontroller und Disks:**
- RAID-Controller mit eigenem Cache
- SSDs bevorzugen (tiefe Latenz, hohe IOPS)
- RAID 10 fuer Leistung und Redundanz
- Genuegend Speicherplatz fuer VM-Images und Snapshots

---

**4. Netzwerkkarten:**
- Mehrere NICs (Redundanz + Trennung von Traffic)
- Hohe Bandbreite (10 GbE oder mehr)
- NIC-Teaming/Bonding fuer Ausfallsicherheit
- Separate NICs fuer Management, VM-Traffic und Storage-Traffic

## 1.3

**1. Hypervisor Typ 1 vs Typ 2:**
- Typ 1: Laeuft direkt auf Hardware (Bare-Metal), z.B. ESXi, Hyper-V. Performanter, fuer Produktion.
- Typ 2: Laeuft auf einem Host-Betriebssystem, z.B. VirtualBox, VMware Workstation. Einfacher, fuer Desktop/Test.

---

**2. Applikationsvirtualisierung:**
Anwendung laeuft isoliert vom Betriebssystem, keine Installation noetig. Z.B. Microsoft App-V, VMware ThinApp.

---

**3. Desktop-Virtualisierung (VDI):**
Virtuelle Desktops laufen auf zentralen Servern, Benutzer greift per Thin-Client oder Browser darauf zu. Z.B. Citrix, VMware Horizon.

---

**4. Container vs. VMs:**
- Container teilen den Host-Kernel, kein eigenes OS, sehr leichtgewichtig, schnell.
- VMs haben eigenes OS, volle Isolation, mehr Ressourcenverbrauch.

---

**5. Emulation vs. Virtualisierung:**
- Emulation: Komplette Hardware wird nachgebildet, auch andere CPU-Architektur moeglich. Langsam.
- Virtualisierung: Nutzt echte Hardware direkt, nur gleiche Architektur. Viel performanter.

---

**6. Weitere virtualisierbare Ressourcen:**
- Netzwerk (VLANs, SDN)
- Storage (SAN, NAS, virtuelle Disks)
- Desktops
- Applikationen
- Drucker/USB-Geraete

---

## 1.4

**1. iLO, DRAC, IPMI:**
- iLO = HP/HPE, DRAC = Dell, IPMI = offener Standard
- Alle sind Remote-Management-Schnittstellen fuer Server, unabhaengig vom Betriebssystem

---

**2. Wozu Remote Server Management:**
- Server fernwarten ohne physischen Zugriff
- Server starten/stoppen/neustarten
- BIOS/Hardware ueberwachen
- Funktioniert auch wenn OS abgestuerzt ist

---

**3. Prozessoren:**
Als KI habe ich keinen echten Server. Du kannst dies in der iLO/DRAC-Weboberfläche oder per Befehl `lscpu` (Linux) ablesen.

---

**4. Memory:**
Ebenfalls in der Management-Oberflaeche einsehbar oder per `free -h` (Linux) / Aufgaben-Manager (Windows).

---

**5. Server neustarten:**
Ueber iLO/DRAC Weboberflaeche: Power Management > Reset. Oder per IPMI-Befehl im Terminal.

---

**6. Von ISO starten:**
Virtual Media Funktion in iLO/DRAC: ISO einbinden, dann Boot-Reihenfolge aendern und neustarten.

---

**7. Zugriff auf Tastatur/Bildschirm/Maus:**
Ueber die "Remote Console" oder "Virtual KVM" Funktion in der iLO/DRAC-Oberflaeche.

---

**8. iLO Abkuerzung:**
**Integrated Lights-Out** (HPE). Bedeutet: Server fernverwalten auch ohne Licht/Personal im Rechenzentrum.