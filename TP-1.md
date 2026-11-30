
# Labo 1 – Installation et découverte de Proxmox — Groupe 23

## 1. Plan d'adressage

| Équipement | Interface | Zone L2 | Adresse | Remarque |
|---|---|---|---|---|
| fwns2301 (pfSense) | vtnet0 – WAN | stuWan | 172.31.90.23/24 | Passerelle et DNS : 172.31.90.254 |
| fwns2301 (pfSense) | vtnet1 – LAN (= MGM) | stuMgm | 172.31.80.223/24 | Accès à la GUI depuis le jump server |
| fwns2301 (pfSense) | vtnet2 – OPT1 | stuVmNet | — | Interface parente du VLAN, sans IP |
| fwns2301 (pfSense) | vtnet2.230 – OPT2 | stuVmNet, VLAN 230 | 10.23.0.254/24 | Passerelle des VMs + DHCP |
| hyps2301 (Proxmox) | nic0 → vmbr0 | stuMgm | 172.31.80.23/24 | Passerelle et DNS : 172.31.80.254, GUI sur le port 8006 |
| hyps2301 (Proxmox) | nic1 → vmnets | stuVmNet | — | Bridge VLAN aware, sans IP |
| Labo1 (Debian, VM 100) | ens18 | VLAN 230 | 10.23.0.51/24 (DHCP) | Passerelle : 10.23.0.254 |

- **VLAN du groupe :** 230 (numéro de groupe suivi d'un 0).
- **Pool DHCP :** de 10.23.0.50 à 10.23.0.100.
- **Jump server :** RDP vers `193.190.65.82:33895` (groupes 21 à 25).

---

## 2. pfSense (fwns2301)

### 2.1 Installation et interfaces
Les interfaces ont été identifiées par leur adresse MAC, relevée dans l'onglet *Hardware* de la VM :

| Interface | MAC | Bridge |
|---|---|---|
| vtnet0 | BC:24:11:4E:73:90 | stuWan |
| vtnet1 | BC:24:11:DA:36:19 | stuMgm |
| vtnet2 | BC:24:11:FE:81:D9 | stuVmNet |

Configuration via le menu console :
- **Assign Interfaces :** WAN = vtnet0, LAN = vtnet1, OPT1 = vtnet2.
- **Set interface IP :**
  - WAN en 172.31.90.23/24, avec la passerelle 172.31.90.254 ;
  - LAN en 172.31.80.223/24, sans passerelle ;
  - **aucun serveur DHCP** sur ces interfaces.

### 2.2 VLAN des VMs (GUI pfSense)
1. **Interfaces > Assignments > VLANs** : création du VLAN de tag **230** sur l'interface parente vtnet2 (OPT1).
2. **Interfaces > Assignments** : ajout de l'interface `vtnet2.230`, qui devient OPT2. Elle est activée en IPv4 statique 10.23.0.254/24, sans passerelle amont.
3. **Firewall > Rules > OPT2** : règle *pass* IPv4, source any, destination any. Sans cette règle, pfSense bloque tout le trafic entrant sur OPT2.
4. **Services > DHCP Server > OPT2** : serveur DHCP activé, pool de 10.23.0.50 à 10.23.0.100.

### 2.3 Validation
- `ping www.google.com` depuis le shell pfSense : **OK** (0 % de perte).

---

## 3. Hyperviseur Proxmox (hyps2301)

### 3.1 Installation
Installation en mode graphique (*Install Proxmox VE (Graphical)*) :
- **Disque cible :** `/dev/vda` (8 Go), en ext4. L'avertissement *low space* (pas de LVM-thin) est attendu.
- **Pays, fuseau, clavier :** Belgium, Europe/Brussels, clavier en-us.
- **Interface de management :** nic0 (BC:24:11:20:6F:D3, reliée à stuMgm).
- **FQDN :** `hyps2301.lab.ephec-ti.be`.
- **IP :** 172.31.80.23/24, passerelle et DNS 172.31.80.254.

Après le redémarrage, la passerelle et Internet répondent depuis le shell Proxmox.

Correspondance entre les interfaces et le matériel de la VM :

| Interface Proxmox | MAC | Bridge (hyp-01) | Usage |
|---|---|---|---|
| nic0 | BC:24:11:20:6F:D3 | stuMgm | Management (vmbr0) |
| nic1 | BC:24:11:7F:BA:B3 | stuVmNet | VMs (vmnets) |
| nic2 | BC:24:11:02:E3:02 | stuMig | Labo suivant |
| nic3 | BC:24:11:65:9F:5B | stuSan | Labo suivant |

> La configuration qui suit a été faite en ligne de commande avec `pvesh`, qui appelle la même API que la GUI. Le résultat est donc identique à une configuration par la GUI, et visible dans celle-ci.

### 3.2 Bridge Linux `vmnets` (§2.4.1)
Ce bridge est le switch virtuel des VMs. Il est relié à nic1, donc à stuVmNet, et il est **VLAN aware** : il fait passer le trafic étiqueté 802.1Q, ce qui permet de placer les VMs dans le VLAN 230.

```bash
pvesh create /nodes/hyps2301/network --iface vmnets --type bridge \
  --bridge_ports nic1 --bridge_vlan_aware 1 --autostart 1
pvesh set /nodes/hyps2301/network        # = "Apply Configuration"
```

Résultat dans `/etc/network/interfaces` :
```
auto vmnets
iface vmnets inet manual
        bridge-ports nic1
        bridge-stp off
        bridge-fd 0
        bridge-vlan-aware yes
        bridge-vids 2-4094
```

### 3.3 Stockage ZFS en miroir (§2.4.2)
Un pool ZFS **mirror** (RAID 1) sur les deux disques de 16 Go stocke les disques des VMs. Si un disque tombe en panne, les données restent disponibles sur l'autre.

```bash
pvesh create /nodes/hyps2301/disks/zfs --name ZFS --raidlevel mirror \
  --devices /dev/vdb,/dev/vdc --compression on --ashift 12 --add_storage 1
```
`zpool status` indique : `ZFS ONLINE`, avec `mirror-0` composé de vdb et vdc.

### 3.4 Image ISO (§2.4.2)
Téléchargement direct sur le stockage `local`. La version 13.1 de l'énoncé a été remplacée par la 13.7, qui est la version actuelle.
```bash
pvesh create /nodes/hyps2301/storage/local/download-url --content iso \
  --filename debian-13.7.0-amd64-netinst.iso \
  --url https://cdimage.debian.org/debian-cd/current/amd64/iso-cd/debian-13.7.0-amd64-netinst.iso
```

### 3.5 Validation du VLAN (§2.5)
Une interface VLAN temporaire a été créée sur l'hyperviseur, afin de vérifier qu'il atteint bien la passerelle pfSense du VLAN 230.
```bash
pvesh create /nodes/hyps2301/network --iface vmnets.230 --type vlan --cidr 10.23.0.253/24
pvesh set /nodes/hyps2301/network
ping -c4 10.23.0.254        # 4/4 reçus
ip neigh                    # 10.23.0.254 -> bc:24:11:fe:81:d9 (MAC vtnet2 du pfSense) REACHABLE
```
L'interface a ensuite été **supprimée**, comme le demande l'énoncé : il ne faut pas d'IP de l'hyperviseur dans le réseau des VMs.
```bash
pvesh delete /nodes/hyps2301/network/vmnets.230
pvesh set /nodes/hyps2301/network
```

---

## 4. Déploiement de la VM Debian (§3)

```bash
qm create 100 --name Labo1 --memory 2048 --cores 1 --sockets 1 --cpu x86-64-v2-AES \
  --ostype l26 --scsihw virtio-scsi-single \
  --ide2 local:iso/debian-13.7.0-amd64-netinst.iso,media=cdrom \
  --virtio0 ZFS:8,iothread=on \
  --net0 virtio,bridge=vmnets,tag=230,firewall=0 \
  --boot 'order=virtio0;ide2;net0'
qm start 100
```
Points imposés par l'énoncé :
- **Disque :** 8 Go en VirtIO Block, stocké sur le pool ZFS.
- **Réseau :** bridge `vmnets` avec le **tag VLAN 230**, firewall Proxmox désactivé.

Installation de Debian 13 :
- installation en mode texte ;
- partitionnement guidé sur le disque entier ;
- logiciels : SSH server et utilitaires standards, **sans environnement graphique** (le disque ne fait que 8 Go) ;
- nom d'hôte `labo1`, utilisateur `etudiant`, clavier belge.

> Un port série (`serial0: socket`) a été ajouté à la VM, et l'installateur a été lancé avec `console=ttyS0,115200n8`, pour pouvoir le piloter depuis le shell de l'hyperviseur (`qm terminal 100`). Ce port ne change pas le fonctionnement de la VM. On peut le retirer dans *Hardware > Serial Port*.

---

## 5. Validation finale

Commandes lancées depuis la VM `labo1` :
```
$ ip -br addr
ens18   UP   10.23.0.51/24            <- IP reçue du DHCP pfSense (VLAN 230)
$ ip route
default via 10.23.0.254 dev ens18     <- passerelle = pfSense OPT2
$ ping -c3 10.23.0.254                -> 3/3 reçus
$ ping -c3 www.google.com             -> 3/3 reçus
$ apt-get update                      -> OK
```

**La VM Debian a un accès complet à Internet : le labo est réussi.**

Chemin parcouru par le trafic : VM (tag 230) → bridge `vmnets` → nic1 → stuVmNet → pfSense `vtnet2.230` (OPT2) → règle allow → NAT sortant sur le WAN → Internet.
