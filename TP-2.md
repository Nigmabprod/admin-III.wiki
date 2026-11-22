<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Wiki – Labo 2 : Clustering et SAN (Proxmox)</h1>
<p><strong>Groupe 23</strong> · Hyperviseur de l'école <strong>hyp-05</strong> · Réalisé le 22/11/2026</p>
<blockquote>
<p>Les images ne sont pas dans ce fichier : chaque mention « [IMAGE NN : fichier] » indique le fichier à insérer à cet endroit (images numérotées dans l'ordre d'insertion). Ce document décrit pas à pas ce qui a été fait, avec les commandes utiles et les captures d'écran, ainsi que les problèmes rencontrés et leurs solutions.</p>
</blockquote>
<hr>
<h2>Sommaire</h2>
<ol>
<li><a href="https://claude.ai/chat/35224d07-6449-47d7-870b-d644aeeceb59#1-r%C3%A9sum%C3%A9-et-valeurs-du-groupe">Résumé et valeurs du groupe</a></li>
<li><a href="https://claude.ai/chat/35224d07-6449-47d7-870b-d644aeeceb59#2-acc%C3%A8s-%C3%A0-linfrastructure">Accès à l'infrastructure</a></li>
<li><a href="https://claude.ai/chat/35224d07-6449-47d7-870b-d644aeeceb59#3-installation-du-second-proxmox-hyps2302">Installation du second Proxmox (hyps2302)</a></li>
<li><a href="https://claude.ai/chat/35224d07-6449-47d7-870b-d644aeeceb59#4-d%C3%A9p%C3%B4ts-et-versions">Dépôts et versions</a></li>
<li><a href="https://claude.ai/chat/35224d07-6449-47d7-870b-d644aeeceb59#5-deuxi%C3%A8me-vm-debian">Deuxième VM Debian</a></li>
<li><a href="https://claude.ai/chat/35224d07-6449-47d7-870b-d644aeeceb59#6-les-trois-bridges">Les trois bridges</a></li>
<li><a href="https://claude.ai/chat/35224d07-6449-47d7-870b-d644aeeceb59#7-cr%C3%A9ation-du-cluster">Création du cluster</a></li>
<li><a href="https://claude.ai/chat/35224d07-6449-47d7-870b-d644aeeceb59#8-configuration-du-san">Configuration du SAN</a></li>
<li><a href="https://claude.ai/chat/35224d07-6449-47d7-870b-d644aeeceb59#9-validation">Validation</a></li>
<li><a href="https://claude.ai/chat/35224d07-6449-47d7-870b-d644aeeceb59#10-probl%C3%A8mes-rencontr%C3%A9s-et-solutions">Problèmes rencontrés et solutions</a></li>
<li><a href="https://claude.ai/chat/35224d07-6449-47d7-870b-d644aeeceb59#11-notes-%C3%A0-conserver">Notes à conserver</a></li>
</ol>
<hr>
<h2>1. Résumé et valeurs du groupe</h2>

Élément | hyps2301 (nœud 1) | hyps2302 (nœud 2)
-- | -- | --
ID de la VM sur le Proxmox de l'école | 4231 | 4232
Interface web | https://172.31.80.23:8006 | https://172.31.80.123:8006
IP gestion (vmbr0) | 172.31.80.23/24 | 172.31.80.123/24
Passerelle / DNS | 172.31.80.254 | 172.31.80.254
Bridge san (MTU 9000) | 10.250.0.23/24 | 10.250.0.123/24
Bridge migration | 10.250.1.23/24 | 10.250.1.123/24
Bridge vmNet | sans IP, VLAN aware | sans IP, VLAN aware

</body></html><!--EndFragment-->
</body>
</html># Wiki – Labo 2 : Clustering et SAN (Proxmox)

**Groupe 23** · Hyperviseur de l'école **hyp-05** · Réalisé le 22/11/2026

> Les images ne sont pas dans ce fichier : chaque mention « [IMAGE NN : fichier] » indique le fichier à insérer à cet endroit (images numérotées dans l'ordre d'insertion). Ce document décrit pas à pas ce qui a été fait, avec les commandes utiles et les captures d'écran, ainsi que les problèmes rencontrés et leurs solutions.

---

## Sommaire

1. [[Résumé et valeurs du groupe](https://claude.ai/chat/35224d07-6449-47d7-870b-d644aeeceb59#1-r%C3%A9sum%C3%A9-et-valeurs-du-groupe)](#1-résumé-et-valeurs-du-groupe)
2. [[Accès à l'infrastructure](https://claude.ai/chat/35224d07-6449-47d7-870b-d644aeeceb59#2-acc%C3%A8s-%C3%A0-linfrastructure)](#2-accès-à-linfrastructure)
3. [[Installation du second Proxmox (hyps2302)](https://claude.ai/chat/35224d07-6449-47d7-870b-d644aeeceb59#3-installation-du-second-proxmox-hyps2302)](#3-installation-du-second-proxmox-hyps2302)
4. [[Dépôts et versions](https://claude.ai/chat/35224d07-6449-47d7-870b-d644aeeceb59#4-d%C3%A9p%C3%B4ts-et-versions)](#4-dépôts-et-versions)
5. [[Deuxième VM Debian](https://claude.ai/chat/35224d07-6449-47d7-870b-d644aeeceb59#5-deuxi%C3%A8me-vm-debian)](#5-deuxième-vm-debian)
6. [[Les trois bridges](https://claude.ai/chat/35224d07-6449-47d7-870b-d644aeeceb59#6-les-trois-bridges)](#6-les-trois-bridges)
7. [[Création du cluster](https://claude.ai/chat/35224d07-6449-47d7-870b-d644aeeceb59#7-cr%C3%A9ation-du-cluster)](#7-création-du-cluster)
8. [[Configuration du SAN](https://claude.ai/chat/35224d07-6449-47d7-870b-d644aeeceb59#8-configuration-du-san)](#8-configuration-du-san)
9. [[Validation](https://claude.ai/chat/35224d07-6449-47d7-870b-d644aeeceb59#9-validation)](#9-validation)
10. [[Problèmes rencontrés et solutions](https://claude.ai/chat/35224d07-6449-47d7-870b-d644aeeceb59#10-probl%C3%A8mes-rencontr%C3%A9s-et-solutions)](#10-problèmes-rencontrés-et-solutions)
11. [[Notes à conserver](https://claude.ai/chat/35224d07-6449-47d7-870b-d644aeeceb59#11-notes-%C3%A0-conserver)](#11-notes-à-conserver)

---

## 1. Résumé et valeurs du groupe

| Élément | `hyps2301` (nœud 1) | `hyps2302` (nœud 2) |
|---|---|---|
| ID de la VM sur le Proxmox de l'école | 4231 | 4232 |
| Interface web | https://172.31.80.23:8006 | https://172.31.80.123:8006 |
| IP gestion (`vmbr0`) | 172.31.80.23/24 | 172.31.80.123/24 |
| Passerelle / DNS | 172.31.80.254 | 172.31.80.254 |
| Bridge `san` (MTU 9000) | 10.250.0.23/24 | 10.250.0.123/24 |
| Bridge `migration` | 10.250.1.23/24 | 10.250.1.123/24 |
| Bridge `vmNet` | sans IP, VLAN aware | sans IP, VLAN aware |

| Paramètre | Valeur |
|---|---|
| Nom du cluster | `cluster-23` |
| Portail iSCSI | `10.250.0.205` |
| Cible iSCSI | `iqn.2005-10.org.freenas.ctl:iqn.2024-10.local:group23` |
| LUN | 500 Go |
| Groupe de volumes LVM | `vg-23` (stockage `san-lvm`) |
| VLAN des VM | `230` (passerelle pfSense `10.23.0.254`) |
| VM 100 `Labo1` | 10.23.0.53 |
| VM 101 `debian2` (`Labo2`) | 10.23.0.54 |

### Correspondance cartes ↔ réseaux

| Réseau | Carte VM | MAC `hyps2301` | MAC `hyps2302` | Nom Linux |
|---|---|---|---|---|
| stuMgm | net0 | BC:24:11:20:6F:D3 | BC:24:11:89:AF:71 | `nic0` |
| stuVmNet | net1 | BC:24:11:7F:BA:B3 | BC:24:11:20:9B:C2 | `nic1` |
| stuMig | net2 | BC:24:11:02:E3:02 | BC:24:11:FF:2E:13 | `nic2` |
| stuSan | net3 | BC:24:11:65:9F:5B | BC:24:11:00:1F:23 | `nic3` |

---

## 2. Accès à l'infrastructure

- **Proxmox de l'école** : https://hyp-01.lab.ephec-ti.be (utilisateur `stu23`). On y voit les trois machines du groupe sur le nœud `hyp-05` : `hyps2301` (4231), `hyps2302` (4232) et `fwns2301` (4233, le pfSense).
- **Serveur de rebond** : Bureau à distance vers `193.190.65.82:33895`. Les interfaces web de `hyps2301` et `hyps2302` ne sont accessibles que depuis ce rebond.

**<img width="811" height="596" alt="image" src="https://github.com/user-attachments/assets/9a2484e5-8816-43b2-bcdb-19804b933c85" />** 
– Proxmox de l'école : les VM du groupe 23 sur hyp-05

Quand l'interface web de `hyps2301` ne répondait pas, on a vérifié depuis le pfSense (option 7, *Ping host*) que `172.31.80.23` était bien joignable.

**<img width="1896" height="717" alt="image" src="https://github.com/user-attachments/assets/b24ccb7f-f926-40e6-a898-39bd41db9537" />** 
– Console pfSense : WAN 172.31.90.23, LAN 172.31.80.223, VLAN 230 en 10.23.0.254

**<img width="1335" height="700" alt="image" src="https://github.com/user-attachments/assets/20faf2bc-5e20-4892-9976-743aa5dc0935" />** 
– Ping depuis le pfSense vers hyps2301 : 0 % de perte

Une fois connecté au rebond, l'interface de `hyps2301` s'affiche :

**<img width="1917" height="886" alt="image" src="https://github.com/user-attachments/assets/80c0f5ba-e244-4465-bb61-b8ef8e973265" />** – Interface web de hyps2301 (Proxmox 9.2.2)

> **Astuce clavier** : le copier-coller ne passe pas à travers le VDI puis le Bureau à distance. Solution : ouvrir ce chat (ou le wiki) dans le navigateur **du rebond** et copier-coller à l'intérieur de la session (Ctrl+Maj+V dans le Shell Proxmox).

---

## 3. Installation du second Proxmox (hyps2302)

Il s'installe sur la VM **4232** du Proxmox de l'école, comme `hyps2301` au labo 1. Vérifiez ses cartes réseau :

**<img width="732" height="537" alt="image" src="https://github.com/user-attachments/assets/3951f631-4dab-47a4-acfd-42cb6b52d1c0" />** – Hardware de la VM 4232 : 3 disques, 4 cartes réseau

- Disque d'installation : celui de **8 Go** (`virtio0`). Les deux disques de 16 Go servent au ZFS.
- Carte de gestion : celle de `stuMgm` (`net0`, MAC BC:24:11:89:AF:71).

À l'écran *Management Network Configuration*, les valeurs par défaut sont fausses : il faut les remplacer.

**<img width="925" height="552" alt="image" src="https://github.com/user-attachments/assets/590f2c8b-5ae1-47b9-b93a-e94b38a22e91" />** – Valeurs par défaut de l'installateur (à remplacer)

| Champ | Valeur à saisir |
|---|---|
| Hostname (FQDN) | `hyps2302.lab.ephec-ti.be` |
| IP Address (CIDR) | `172.31.80.123` / `24` |
| Gateway | `172.31.80.254` |
| DNS Server | `172.31.80.254` |

**<img width="1177" height="547" alt="image" src="https://github.com/user-attachments/assets/11d2b038-ac2c-4fc8-80c0-af344ffccb8a" />** – Installateur : écran réseau de hyps2302

Après le redémarrage, la connexion `root` donne :

**<img width="593" height="257" alt="image" src="https://github.com/user-attachments/assets/4a9c4755-f48f-49f1-bf55-a47747154de6" />** – Premier login sur hyps2302 (Proxmox 9, noyau 7.0.2-6-pve)

Vérification du réseau :

```bash
ip -br addr
ping -c 2 172.31.80.254
```

**<img width="621" height="432" alt="image" src="https://github.com/user-attachments/assets/d75d70f4-f7d3-4592-9b08-baf438ec8fa9" />** – hyps2302 : vmbr0 en 172.31.80.123, le ping vers la passerelle répond

`nic1`, `nic2` et `nic3` sont en `DOWN` : c'est normal, elles ne sont pas encore dans un bridge.

---

## 4. Dépôts et versions

Sur **chaque nœud**, remplacer les dépôts payants par le dépôt gratuit (sans abonnement) :

```bash
df -h /
cd /etc/apt/sources.list.d
for f in pve-enterprise.sources ceph.sources; do [ -f $f ] && mv $f $f.disabled; done
cat > pve-no-subscription.sources <<'EOF'
Types: deb
URIs: http://download.proxmox.com/debian/pve
Suites: trixie
Components: pve-no-subscription
Signed-By: /usr/share/keyrings/proxmox-archive-keyring.gpg
EOF
apt update
pveversion
```

Les deux nœuds doivent être dans la même version majeure (9.2.x). Le disque système fait 8 Go et se remplit vite (`/` à 70-80 %) : **ne pas lancer `apt full-upgrade`** sans nécessité.

---

## 5. Deuxième VM Debian

À faire sur le **nœud 1** (`hyps2301`), qui héberge déjà la VM 100 `Labo1`. Le nœud 2 doit rester **vide** avant de rejoindre le cluster.

```bash
qm clone 100 101 --name Labo2 --full --storage ZFS
```

Cette commande a d'abord échoué :

**<img width="932" height="415" alt="image" src="https://github.com/user-attachments/assets/31f1a881-4a96-41f8-9b5f-1884393a2363" />** – Échec du clonage : out of space

Cause : le disque de la VM 100 réserve 8,13 Go (`REFRESERV`) sur un pool d'environ 15 Go.

**<img width="496" height="132" alt="image" src="https://github.com/user-attachments/assets/c1b97cc5-c71d-41eb-b0d6-c63763524652" />** – zfs list : 6,88 Go libres, réservation de 8,13 Go

Solution (thin provisioning), puis relancer le clonage :

```bash
pvesm set ZFS --sparse 1
qm clone 100 101 --name Labo2 --full --storage ZFS
```

Dans la console de la copie, changer son nom : `hostnamectl set-hostname debian2` et corriger `/etc/hosts`.

---

## 6. Les trois bridges

### 6.1 Nœud 1 (`hyps2301`)

Éteindre les VM (`qm shutdown 100 && qm shutdown 101`), puis relever les interfaces :

```bash
ip -br link
cat /etc/network/interfaces
```

**<img width="947" height="247" alt="image" src="https://github.com/user-attachments/assets/1213e358-ecdc-4e2f-bd39-9dcabbfffcb6" />** – ip -br link : nic0 à nic3, bridges vmbr0 et vmnets

Le fichier d'origine contient `vmbr0` et l'ancien bridge `vmnets` du labo 1 (sur `nic1`) :

**<img width="1000" height="593" alt="image" src="https://github.com/user-attachments/assets/4231242b-7004-44b6-9428-ab07604d64e0" />** – Fichier d'origine, première partie

**<img width="587" height="421" alt="image" src="https://github.com/user-attachments/assets/0ce6d32f-db8b-4db7-922d-c281950e7415" />** – Fichier d'origine, seconde partie : vmbr0 et vmnets

On renomme `vmnets` en `vmNet` (il garde `nic1` et les VLAN), on passe `nic3` en MTU 9000 et on ajoute `san` et `migration` :

```bash
cp /etc/network/interfaces /root/interfaces.bak

sed -i 's/vmnets/vmNet/g' /etc/network/interfaces
sed -i '/^iface nic3 inet manual/a\    mtu 9000' /etc/network/interfaces
sed -i '/^source /d' /etc/network/interfaces

cat >> /etc/network/interfaces <<'EOF'
auto san
iface san inet static
    address 10.250.0.23/24
    bridge-ports nic3
    bridge-stp off
    bridge-fd 0
    mtu 9000

auto migration
iface migration inet static
    address 10.250.1.23/24
    bridge-ports nic2
    bridge-stp off
    bridge-fd 0

source /etc/network/interfaces.d/*
EOF
```

Appliquer (à taper à la main) et vérifier :

```bash
ifreload -a
ip -br addr
ip link show san | grep mtu
ip link show nic3 | grep mtu
```

Résultat attendu :

```
vmbr0      UP   172.31.80.23/24
vmNet      UP   (sans IP)
san        UP   10.250.0.23/24
migration  UP   10.250.1.23/24
```

### 6.2 Nœud 2 (`hyps2302`)

Le fichier contient déjà `iface nic1/2/3 inet manual` : on ne les redéfinit pas, on ajoute seulement `mtu 9000` sous `nic3` et les trois bridges.

```bash
sed -i '/^iface nic3 inet manual/a\    mtu 9000' /etc/network/interfaces

cat >> /etc/network/interfaces <<'EOF'

auto san
iface san inet static
    address 10.250.0.123/24
    bridge-ports nic3
    bridge-stp off
    bridge-fd 0
    mtu 9000

auto migration
iface migration inet static
    address 10.250.1.123/24
    bridge-ports nic2
    bridge-stp off
    bridge-fd 0

auto vmNet
iface vmNet inet manual
    bridge-ports nic1
    bridge-stp off
    bridge-fd 0
    bridge-vlan-aware yes
    bridge-vids 2-4094
EOF

ifreload -a
ip -br addr
```

### 6.3 VM sur `vmNet`

Pour chaque VM : *Hardware > Network Device > Modifier* : bridge **`vmNet`**, VLAN Tag **`230`**, Firewall décoché. Dans la console : `ip -br addr` (IP en `10.23.0.x`) puis `ping -c 3 8.8.8.8`.

**<img width="687" height="61" alt="image" src="https://github.com/user-attachments/assets/d5f5dc88-abc0-4408-84a7-0f9cec2db083" />** – labo1 : IP 10.23.0.53/24 sur ens18

### 6.4 Contrôles réseau (depuis `hyps2301`)

```bash
ping -c 3 10.250.1.123                    # réseau migration
ping -c 3 10.250.0.205                    # portail iSCSI
ping -c 3 -M do -s 8972 10.250.0.123      # SAN avec MTU 9000
```

Le test `-s 8972` doit répondre avec des lignes `8980 bytes from 10.250.0.123`.

---

## 7. Création du cluster

> ⚠️ **Irréversible.** Le nœud 2 ne doit contenir aucune VM.

**Sur `hyps2301`** :

```bash
pvecm create cluster-23 --link0 10.250.1.23
pvecm status
```

(Un « Cannot initialize CMAP service » juste après la création est normal : corosync démarre. Relancer `pvecm status`.)

**Sur `hyps2302`** :

```bash
pvecm add 10.250.1.23 --link0 10.250.1.123 --use_ssh
```

Mot de passe `root` de `hyps2301`, puis `yes` à la question de l'empreinte. La page web de `hyps2302` est indisponible 1 à 2 minutes ensuite (nouveau certificat).

Vérification :

```bash
pvecm status
pvecm nodes
```

```
Name:             cluster-23
Nodes:            2
Quorate:          Yes

Membership information
    Nodeid      Votes Name
         1          1 hyps2301
         2          1 hyps2302 (local)
```

**Réglages sur `hyps2301`** :

```bash
pvesm set ZFS --nodes hyps2301
pvesh set /cluster/options --migration type=secure,network=10.250.1.0/24
cat /etc/pve/datacenter.cfg
```

Le stockage `ZFS` n'existe que sur le nœud 1 ; sans cette commande, le nœud 2 l'affiche en erreur.

---

## 8. Configuration du SAN

Lister les cibles du portail et repérer **celle du groupe 23** :

```bash
pvesm scan iscsi 10.250.0.205
```

```
iqn.2005-10.org.freenas.ctl:iqn.2024-10.local:group21 10.250.0.205:3260
iqn.2005-10.org.freenas.ctl:iqn.2024-10.local:group22 10.250.0.205:3260
iqn.2005-10.org.freenas.ctl:iqn.2024-10.local:group23 10.250.0.205:3260   <-- la nôtre
iqn.2005-10.org.freenas.ctl:iqn.2024-10.local:group24 10.250.0.205:3260
```

> Ne jamais utiliser la cible ou le LUN d'un autre groupe : le SAN est partagé.

**iSCSI** (*Centre de données > Stockage > Ajouter > iSCSI*) :

| Champ | Valeur |
|---|---|
| ID | `san-iscsi` |
| Portail | `10.250.0.205` |
| Cible | `…:group23` |
| Nœuds | tous |
| Utiliser les LUN directement | décoché |

Vérification : `iscsiadm -m session` montre la session vers `group23`, et `lsblk` un disque de **500 Go** (`sda`) sans partition.

**LVM partagé** (*Stockage > Ajouter > LVM*) :

| Champ | Valeur |
|---|---|
| ID | `san-lvm` |
| Stockage de base | `san-iscsi` |
| Volume de base | le LUN de 500 Go du groupe 23 |
| Groupe de volumes | `vg-23` |
| Contenu | Image disque |
| Partagé | coché |
| Nœuds | tous |

> La création efface le LUN choisi.

Vérification, sur **chaque nœud** :

```bash
pvesm status
vgs
```

```
Name        Type     Status     Total (KiB)
local       dir      active         6733592
san-iscsi   iscsi    active               0
san-lvm     lvm      active       524279808
  VG    #PV #LV #SN Attr   VSize   VFree
  vg-23   1   0   0 wz--n- 499.99g 499.99g
```

`ZFS` est `disabled` sur `hyps2302` : c'est voulu.

---

## 9. Validation

1. Les deux VM sont démarrées, sur `vmNet` avec le VLAN 230.
2. Retirer l'ISO du lecteur CD/DVD de la VM à migrer (*Hardware > CD/DVD Drive > Ne pas utiliser de média*), sinon la migration échoue.
3. Migrer la **VM 101** vers `hyps2302`, stockage cible **`san-lvm`** (clic droit > *Migrer*), ou :

```bash
qm migrate 101 hyps2302 --online --with-local-disks --targetstorage san-lvm
```

Journal de la migration (extrait) :

```
use dedicated network address for sending migration traffic (10.250.1.123)
starting migration of VM 101 to node 'hyps2302' (10.250.1.123)
found local disk 'ZFS:vm-101-disk-0' (attached)
volume 'ZFS:vm-101-disk-0' is 'san-lvm:vm-101-disk-0' on the target
mirror-virtio0: transferred 8.0 GiB of 8.0 GiB (100.00%) in 11s, ready
average migration speed: 2.0 GiB/s - downtime 75 ms
migration finished successfully (duration 00:00:26)
TASK OK
```

Résultat : la VM 101 est sous `hyps2302`, son disque est sur `san-lvm`, et sa carte réseau reste sur `vmNet`, tag 230 :

**<img width="1913" height="745" alt="image" src="https://github.com/user-attachments/assets/aa897b1e-bacf-4336-985e-1f40b381c6c7" />** – VM 101 sur hyps2302 : disque san-lvm, carte réseau vmNet tag 230

**<img width="1913" height="427" alt="image" src="https://github.com/user-attachments/assets/c5345cb5-26d3-4a51-aa1e-19c12bb6a792" />** – Cluster cluster-23 : les deux nœuds et leurs stockages san-iscsi et san-lvm

### Tests de connectivité

`debian2` (VM 101, sur `hyps2302`) vers `labo1` (VM 100, sur `hyps2301`) :

**<img width="1913" height="427" alt="image" src="https://github.com/user-attachments/assets/840c77b0-bf43-41cd-b0a9-16f4851cf929" />** – debian2 vers labo1 (10.23.0.53) : 0 % de perte

`debian2` vers Internet :

**<img width="578" height="187" alt="image" src="https://github.com/user-attachments/assets/a87d908a-7c39-4cf0-9e59-932b38a83948" />** – debian2 vers 8.8.8.8 : 0 % de perte

`labo1` vers `debian2` (10.23.0.54) :

**<img width="583" height="191" alt="image" src="https://github.com/user-attachments/assets/b5b5993a-a1b4-4b5b-9374-96781f05bd90" />** – labo1 vers debian2 : 0 % de perte

✅ **Labo validé** : cluster à deux nœuds, SAN partagé, migration à chaud et VM qui communiquent à travers les deux hyperviseurs.

---

## 10. Problèmes rencontrés et solutions

| Problème | Cause | Solution |
|---|---|---|
| Écran bloqué sur « Booting from Hard Disk… » après avoir interrompu l'installation | Le disque n'a pas de système installé | Relancer l'installation depuis l'ISO |
| Pas de bouton **Edit** sur le Boot Order | Droits limités sur le Proxmox de l'école | Menu de démarrage (Échap) pour choisir le CD/DVD, ou demander au prof |
| Shutdown : « got timeout » | VM bloquée | Utiliser **Stop** (flèche à côté de Shutdown) |
| `ping -c 10.23.0.53` : « invalid argument » | `-c` attend un nombre | `ping -c 3 10.23.0.53` (sans `/24`) |
| Clonage : « out of space » | Réservation ZFS de 8,13 Go | `pvesm set ZFS --sparse 1` |
| Copier-coller impossible (VDI + RDP) | Presse-papiers non redirigé | Copier depuis le navigateur du rebond, Ctrl+Maj+V ; retaper à la main les commandes courtes |
| Collage : `^[[200~` devant la commande | Caractères parasites du collage | Retaper `ifreload -a` à la main |
| `san` en `DOWN` sur `hyps2302` juste après `ifreload` | Bridge en retard | Réexécuter `ip -br addr` (passé `UP`) |
| Ping à 8972 octets perdu | `nic3` de `hyps2302` en MTU 1500 | `mtu 9000` sous `iface nic3` puis `ifreload -a` |
| `pvecm add` : « hostname verification failed » | Certificat établi au nom du serveur, pas à l'IP | Ajouter `--use_ssh` |
| `pvecm add` : « Permission denied (publickey,password) » | Mauvais mot de passe `root` | Redéfinir avec `passwd root` sur `hyps2301` |
| `ZFS` en erreur sur `hyps2302` | Le stockage n'existe que sur le nœud 1 | `pvesm set ZFS --nodes hyps2301` |

Captures des problèmes de démarrage de `hyps2302` :

**[IMAGE 21 : 21-booting-from-hard-disk.png]** – Écran « Booting from Hard Disk… »

**[IMAGE 22 : 22-boot-order-vm4232.png]** – Boot Order de la VM 4232 : virtio0, ide0, net0 (modification impossible)

Capture de l'erreur de ping (option `-c` mal utilisée) :

**[IMAGE 23 : 23-erreur-ping-c.png]** – ping: invalid argument

---

## 11. Notes à conserver

- **Mot de passe `root`** des deux nœuds (il est partagé depuis la formation du cluster) : _à noter ici, en privé_.
- Le cluster ne peut ni être modifié ni supprimé : en cas d'erreur grave, il faut réinstaller les hyperviseurs.
- Garder le chemin de secours : `/root/interfaces.bak` sur `hyps2301` contient la configuration réseau d'avant le labo.
- Commandes de suivi utiles :

```bash
pvecm status        # état du cluster
pvecm nodes         # liste des nœuds
pvesm status        # état des stockages
iscsiadm -m session # session iSCSI
qm list             # VM du nœud
```

---

## Annexe : liste des images à insérer (dans l'ordre)

| N° | Fichier | Contenu |
|---|---|---|
| 01 | `01-proxmox-ecole-vms-groupe23.png` | Proxmox de l'école : les VM du groupe 23 sur hyp-05 |
| 02 | `02-console-pfsense.png` | Console pfSense : WAN 172.31.90.23, LAN 172.31.80.223, VLAN 230 en 10.23.0.254 |
| 03 | `03-pfsense-ping-hyps2301.png` | Ping depuis le pfSense vers hyps2301 : 0 % de perte |
| 04 | `04-gui-hyps2301-connecte.png` | Interface web de hyps2301 (Proxmox 9.2.2) |
| 05 | `05-hardware-vm4232.png` | Hardware de la VM 4232 : 3 disques, 4 cartes réseau |
| 06 | `06-installateur-reseau-defaut.png` | Valeurs par défaut de l'installateur (à remplacer) |
| 07 | `07-installateur-reseau-hyps2302.png` | Installateur : écran réseau de hyps2302 |
| 08 | `08-hyps2302-premier-login.png` | Premier login sur hyps2302 (Proxmox 9, noyau 7.0.2-6-pve) |
| 09 | `09-hyps2302-ip-et-ping.png` | hyps2302 : vmbr0 en 172.31.80.123, le ping vers la passerelle répond |
| 10 | `10-clone-out-of-space.png` | Échec du clonage : out of space |
| 11 | `11-zfs-list.png` | zfs list : 6,88 Go libres, réservation de 8,13 Go |
| 12 | `12-ip-link-hyps2301.png` | ip -br link : nic0 à nic3, bridges vmbr0 et vmnets |
| 13 | `13-interfaces-avant-1.png` | Fichier d'origine, première partie |
| 14 | `14-interfaces-avant-2.png` | Fichier d'origine, seconde partie : vmbr0 et vmnets |
| 15 | `15-labo1-ip.png` | labo1 : IP 10.23.0.53/24 sur ens18 |
| 16 | `16-vm101-sur-hyps2302.png` | VM 101 sur hyps2302 : disque san-lvm, carte réseau vmNet tag 230 |
| 17 | `17-arbre-cluster-summary.png` | Cluster cluster-23 : les deux nœuds et leurs stockages san-iscsi et san-lvm |
| 18 | `18-ping-debian2-vers-labo1.png` | debian2 vers labo1 (10.23.0.53) : 0 % de perte |
| 19 | `19-ping-debian2-internet.png` | debian2 vers 8.8.8.8 : 0 % de perte |
| 20 | `20-ping-labo1-vers-debian2.png` | labo1 vers debian2 : 0 % de perte |
| 21 | `21-booting-from-hard-disk.png` | Écran « Booting from Hard Disk… » |
| 22 | `22-boot-order-vm4232.png` | Boot Order de la VM 4232 : virtio0, ide0, net0 (modification impossible) |
| 23 | `23-erreur-ping-c.png` | ping: invalid argument |