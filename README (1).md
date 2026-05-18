# 01 — Mise en place d'une Infrastructure Réseau Sécurisée

## 🎯 Objectif
Déploiement d'une infrastructure réseau complète et sécurisée dans un environnement virtualisé, intégrant les principaux services réseau, la segmentation, la détection d'intrusions et l'authentification centralisée.

---

## 🏗️ Architecture

```
                    [INTERNET]
                        |
                  [Firewall Sophos XG]
                        |
              +---------+---------+
              |                   |
         [DMZ - VLAN 10]    [LAN - VLAN 20]
         Serveur WEB         Postes clients
              |                   |
         [HAProxy]          [Active Directory]
              |              DNS | DHCP | GPO
              |                   |
         [Serveur WEB]      [Serveur RADIUS]
                                  |
                            [IDS Snort]
```

---

## 🛠️ Technologies utilisées

| Service | Technologie | Rôle |
|---|---|---|
| Firewall | Sophos XG | Filtrage et politiques de sécurité |
| Annuaire | Active Directory (Windows Server) | Gestion des utilisateurs et GPO |
| DNS/DHCP | Windows Server | Attribution IP et résolution de noms |
| VPN | OpenVPN / Sophos | Accès distants sécurisés |
| Authentification | FreeRADIUS + 802.1X | Contrôle d'accès réseau |
| IDS | Snort | Détection d'intrusions réseau |
| Load Balancer | HAProxy | Haute disponibilité |
| Redondance | RAID 1 | Continuité de service |
| Supervision | Nagios | Monitoring réseau et système |
| Inventaire | OCS Inventory + GLPI | Gestion du parc informatique |
| Segmentation | VLAN (Cisco Packet Tracer) | Isolation des flux réseau |

---

## 📋 Etapes de déploiement

### 1. Installation Windows Server & Active Directory
```powershell
# Installation du rôle AD DS
Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools

# Promotion en contrôleur de domaine
Install-ADDSForest -DomainName "benjamin.local" -InstallDns
```

### 2. Configuration DNS & DHCP
```powershell
# Ajout d'une plage DHCP
Add-DhcpServerv4Scope -Name "LAN" -StartRange 192.168.1.10 `
  -EndRange 192.168.1.100 -SubnetMask 255.255.255.0

# Ajout enregistrement DNS A
Add-DnsServerResourceRecordA -Name "serveur-web" `
  -ZoneName "benjamin.local" -IPv4Address "192.168.1.50"
```

### 3. Configuration des VLANs (Cisco IOS)
```
Switch(config)# vlan 10
Switch(config-vlan)# name DMZ
Switch(config)# vlan 20
Switch(config-vlan)# name LAN
Switch(config)# interface fastEthernet 0/1
Switch(config-if)# switchport mode access
Switch(config-if)# switchport access vlan 10
```

### 4. Déploiement Snort (IDS)
```bash
# Installation
sudo apt install snort -y

# Règle de détection scan Nmap
alert tcp any any -> $HOME_NET any \
  (msg:"Scan Nmap detecte"; flags:S; threshold:type threshold, \
  track by_src, count 10, seconds 1; sid:1000001;)

# Lancement
sudo snort -A console -q -c /etc/snort/snort.conf -i eth0
```

### 5. Configuration RADIUS (802.1X)
```bash
# /etc/freeradius/3.0/users
benjamin Cleartext-Password := "motdepasse"
  Service-Type = Framed-User,
  Framed-Protocol = PPP

# Test d'authentification
radtest benjamin motdepasse 127.0.0.1 0 testing123
```

### 6. HAProxy — Load Balancing
```
frontend http_front
  bind *:80
  default_backend serveurs_web

backend serveurs_web
  balance roundrobin
  server web1 192.168.1.51:80 check
  server web2 192.168.1.52:80 check
```

---

## 🎓 Compétences acquises

- Administration Windows Server (AD, DNS, DHCP, GPO)
- Segmentation réseau par VLAN
- Sécurisation périmétrique (Firewall, VPN, IDS)
- Authentification centralisée (RADIUS, 802.1X)
- Supervision réseau (Nagios, GLPI)
- Haute disponibilité (HAProxy, RAID)
