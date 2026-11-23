# Labo 3 – Active Directory — Groupe 23

## 1. Vue d'ensemble

| Élément | Valeur |
|---|---|
| Domaine (forêt) | `groupe23.lab` – NetBIOS `GROUPE23` – niveau fonctionnel Windows Server 2016 (`WinThreshold`) |
| Contrôleur de domaine | **DCS2301** – VM 200 sur hyps2301 – VLAN 230 – `10.23.0.10/24` (statique) |
| Poste client | **WKS2301** – VM 201 sur hyps2301 – VLAN 231 – `10.23.1.50/24` (DHCP) |
| OS des deux VMs | Windows Server 2025 Standard Evaluation (Desktop Experience) |
| Matériel des VMs | 2 vCPU, 4 Go RAM, disque 40 Go VirtIO SCSI sur `san-lvm`, carte VirtIO, agent QEMU |

### Plan d'adressage

| Sous-réseau | VLAN | Passerelle (pfSense) | Rôle | DHCP |
|---|---|---|---|---|
| `10.23.0.0/24` | 230 | `10.23.0.254` (OPT2) | Serveurs | AD, étendue `10.23.0.100-150` |
| `10.23.1.0/24` | 231 | `10.23.1.254` (OPT3 « VMCLIENTS ») | Clients | AD via **relais DHCP** pfSense, étendue `10.23.1.50-150` |

Le serveur et le client sont dans **deux sous-réseaux séparés**, comme le demande l'énoncé. pfSense route entre les deux (règle *allow any* sur chaque interface).

---

## 2. Prérequis : stockage des ISO

**But :** avoir de la place pour les ISO Windows (6 Go) et virtio (0,9 Go).

1. Suppression de l'ancienne VM `Labo1` et du pool ZFS mirror sur hyps2301 (*Datacenter > Storage > ZFS > Remove*, puis `zpool destroy ZFS`). hyps2302 n'avait pas de ZFS.
2. **Directory sur chaque hyperviseur** (*Node > Disks > Directory > Create*, sans cocher « Add Storage ») : disque `/dev/vdb` (16 Go), ext4, nom `isos`, monté sur `/mnt/pve/isos`.
   ```bash
   pvesh create /nodes/hyps2301/disks/directory --device /dev/vdb --name isos --filesystem ext4 --add_storage 0
   pvesh create /nodes/hyps2302/disks/directory --device /dev/vdb --name isos --filesystem ext4 --add_storage 0
   ```
3. **Directory au niveau Datacenter** (*Datacenter > Storage > Add > Directory*), avec le contenu **ISO image** :
   ```bash
   pvesm add dir isos --path /mnt/pve/isos --content iso --is_mountpoint yes
   ```
4. Téléchargement des ISO dans `isos` : Windows Server 2025 Evaluation (lien de l'énoncé) et `virtio-win.iso` (0.1.302).

> Les disques des VMs Windows sont sur le stockage partagé **`san-lvm`** du labo 2 (iSCSI, 500 Go), pas sur le stockage local.

---

## 3. pfSense : VLAN 231 pour les clients

| Réglage (GUI) | Valeur |
|---|---|
| *Interfaces > Assignments > VLANs* | tag **231** sur `vtnet2` (stuVmNet) |
| *Interfaces > Assignments* | nouvelle interface `vtnet2.231` → **OPT3**, renommée **VMCLIENTS**, IPv4 statique `10.23.1.254/24` |
| *Firewall > Rules > VMCLIENTS* | pass IPv4 any → any |
| *Services > DHCP Server > OPT2* | **désactivé** : c'est l'AD qui distribue les adresses |
| *Services > DHCP Relay* | activé sur **VMCLIENTS**, serveur cible `10.23.0.10` |

**Pourquoi un relais ?** Une requête DHCP est un broadcast, qui ne traverse pas un routeur. pfSense capte donc les broadcasts du VLAN 231 et les transmet en unicast au DHCP de l'AD, qui se trouve dans le VLAN 230.

---

## 4. Installation des deux Windows Server 2025

- **VM 200 `dcs2301`** : bridge `vmNet`, tag **230**.
- **VM 201 `wks2301`** : bridge `vmNet`, tag **231**.
- **Matériel commun :** disque **VirtIO SCSI** 40 Go (`san-lvm`), carte **VirtIO**, firewall Proxmox désactivé, *QEMU Guest Agent* activé.
- **Lecteurs CD :** ISO Windows (`ide2`) et ISO `virtio-win` (`ide0`).

Windows n'a pas les pilotes VirtIO de base. Il faut donc charger le pilote disque pendant l'installation, puis installer les autres pilotes après :
- **Pendant l'installation :** *Load driver* → `vioscsi\2k25\amd64` sur l'ISO virtio, sinon aucun disque n'apparaît.
- **Après l'installation :** lancer `virtio-win-guest-tools.exe` à la racine de l'ISO virtio. Il installe les pilotes réseau (NetKVM), le ballooning et l'**agent QEMU**.

> Nous avons automatisé l'installation avec un fichier `autounattend.xml`, placé sur une petite ISO supplémentaire. Ce fichier choisit l'édition Standard (Desktop Experience), charge `vioscsi`, partitionne le disque, définit le nom de la machine, le fuseau horaire *Romance Standard Time* (Bruxelles) et le clavier belge, puis lance `virtio-win-guest-tools.exe` à la première ouverture de session. Le résultat est le même qu'une installation à la main.

---

## 5. Contrôleur de domaine DCS2301

### 5.1 Configuration de base
- **Nom :** `DCS2301`. Convention du groupe : rôle + `s` + numéro de groupe + index, comme `hyps2301` et `fwns2301`.
- **Fuseau horaire :** *(UTC+01:00) Brussels* (`Romance Standard Time`).
- **Réseau :** carte renommée `LAN-Serveurs`, IP statique `10.23.0.10/24`, passerelle `10.23.0.254`.

### 5.2 Rôles et fonctionnalités
*Server Manager > Add Roles and Features* :
- **Active Directory Domain Services**
- **DNS Server**
- **DHCP Server**
- **File Server** (*File and Storage Services*)

```powershell
Install-WindowsFeature AD-Domain-Services, DNS, DHCP, FS-FileServer -IncludeManagementTools
```

### 5.3 Promotion en contrôleur de domaine
*Promote this server to a domain controller > Add a new forest*, domaine racine `groupe23.lab`, DNS intégré, mot de passe DSRM défini. Le serveur redémarre ensuite tout seul.
```powershell
Install-ADDSForest -DomainName groupe23.lab -DomainNetbiosName GROUPE23 -InstallDns `
    -ForestMode WinThreshold -DomainMode WinThreshold -SafeModeAdministratorPassword (Read-Host -AsSecureString)
```
L'avertissement sur la **délégation DNS** est normal : la zone parente `.lab` n'existe pas.

### 5.4 Configuration après la promotion

**DNS**
- Le DC utilise **sa propre IP** (`10.23.0.10`) comme serveur DNS.
- Un redirecteur envoie les noms externes au résolveur de pfSense (`10.23.0.254`).
- Deux zones de recherche inversée sont créées : `0.23.10.in-addr.arpa` et `1.23.10.in-addr.arpa`.

**DHCP**
- Le serveur DHCP est **autorisé dans l'AD** (*DHCP console > Authorize*). On crée aussi ses groupes de sécurité (*Complete DHCP configuration* dans Server Manager).
- Options communes : DNS `10.23.0.10`, domaine `groupe23.lab`.
- Deux étendues, chacune avec sa passerelle :

| Étendue | Plage | Routeur (option 003) |
|---|---|---|
| VLAN230-Serveurs | `10.23.0.100 – 150` | `10.23.0.254` |
| VLAN231-Clients | `10.23.1.50 – 150` | `10.23.1.254` |

**Partage de fichiers** : `\\DCS2301\Commun` (dossier `C:\Partages\Commun`), avec le contrôle total pour *Domain Admins* et la modification pour *Domain Users*.

### 5.5 Vérification : `dcdiag`

- **`dcdiag /test:DNS` :** tous les tests passent (`PASS PASS PASS PASS PASS PASS`).
- **`dcdiag` :** tous les tests passent (Advertising, Replications, SysVolCheck, NetLogons, Services, KnowsOfRoleHolders, RidManager…), **sauf deux** :
  - **`DFSREvent`** : pendant le redémarrage de la promotion, le service de réplication DFSR a démarré avant qu'AD ne réponde, ce qui a laissé des événements 1202 et 6016.
  - **`SystemLog`** : au premier démarrage du rôle DHCP, il n'était pas encore autorisé dans l'AD et ses groupes locaux n'existaient pas encore (événements 1046, 1059, 0x40B et 0x40C).

  Ces deux tests lisent les erreurs des **24 dernières heures**. Il s'agit ici d'événements de l'installation, corrigés depuis, donc ils repasseront au vert d'eux-mêmes.

---

## 6. ADUC : OU, utilisateur et groupe

Console *Active Directory Users and Computers* (*Server Manager > Tools*).

**Limite rencontrée :** il est impossible de créer `OU=users` et `OU=Computers` directement à la racine du domaine. AD refuse deux objets frères de même nom, et les conteneurs par défaut **`CN=Users`** et **`CN=Computers`** existent déjà (« *name that is already in use* »). Les trois OU sont donc placées sous une OU parente **`Groupe23`**, qui donne aussi la structure hiérarchique recommandée :

```
groupe23.lab
├── Builtin, Users, Computers…      (conteneurs par défaut)
├── Domain Controllers               (OU par défaut)
└── Groupe23                          (OU)
    ├── users      → Noah Ketels (noah.ketels@groupe23.lab)
    ├── Groups     → students (groupe de sécurité, étendue Globale)
    └── Computers  → WKS2301
```

- **Utilisateur :** *Noah Ketels*, identifiant `noah.ketels`, créé dans `users`.
- **Groupe :** `students` (*Security*, *Global*), créé dans `Groups`.
- **Appartenance :** `noah.ketels` est membre de `students`.

---

## 7. Poste client WKS2301

1. **DNS = serveur AD.** Le client est en DHCP : il reçoit `10.23.1.50`, la passerelle `10.23.1.254` et le **DNS `10.23.0.10`** par le relais. On le vérifie avec `Resolve-DnsName groupe23.lab`, qui renvoie `10.23.0.10`.
2. **Jonction au domaine** (*System > Rename this PC (advanced) > Domain : groupe23.lab*), puis redémarrage :
   ```powershell
   Add-Computer -DomainName groupe23.lab -Credential GROUPE23\Administrator -Restart
   ```
3. Dans ADUC, `WKS2301` apparaît dans le conteneur **`CN=Computers`**. Il a été **déplacé dans `OU=Computers,OU=Groupe23`** (clic droit > *Move*).
4. **Connexion avec le compte du domaine :** sur WKS2301, *Other user*, « Sign in to: **GROUPE23** », `noah.ketels`.
   - **Résultat :** la session s'ouvre et `Win32_ComputerSystem.UserName` vaut `GROUPE23\noah.ketels`.
   - **Réseau :** le profil réseau est *DomainAuthenticated* et l'accès Internet fonctionne.

---

## 8. Gestion du domaine par GPO

*Group Policy Management* (`gpmc.msc`) :

| GPO | Liée à | Contenu |
|---|---|---|
| **GPO-NTP-PDC** | `Domain Controllers` | *Computer Config > Admin Templates > System > Windows Time Service > Time Providers* : client NTP activé, `NtpServer = be.pool.ntp.org,0x9 time.windows.com,0x9`, `Type = NTP`, serveur NTP activé |
| **GPO-NTP-Clients** | `Groupe23/Computers` | client NTP activé, `Type = NT5DS` (heure prise sur la hiérarchie du domaine) |
| **Default Domain Policy** | domaine | *Computer Config > Windows Settings > Security Settings > Account Policies* : voir le tableau suivant |
| **GPO-RDP-Students** | `Groupe23/Computers` | voir 8.3 |

### 8.1 Stratégie NTP unifiée
L'**émulateur PDC** (DCS2301) est la référence horaire de tout le domaine : il se synchronise sur une source externe. Les autres machines se synchronisent sur la hiérarchie AD.
- **Sur le DC :** `w32tm /query /source` renvoie `be.pool.ntp.org,0x9`, avec la configuration marquée *(Policy)*.
- **Sur le client :** `w32tm /query /source` renvoie `DCS2301.groupe23.lab`.

### 8.2 Complexité des mots de passe
| Paramètre | Valeur |
|---|---|
| Password must meet complexity requirements | **Enabled** |
| Minimum password length | 12 |
| Enforce password history | 24 |
| Maximum / Minimum password age | 90 j / 1 j |
| Account lockout threshold / duration / reset | 5 essais / 15 min / 15 min |

La politique de mots de passe des comptes du domaine n'est lue que dans une GPO **liée à la racine du domaine**, d'où le choix de la *Default Domain Policy*.
- **Vérification sur le client :** `net accounts /domain` affiche les valeurs ci-dessus.
- **Vérification sur le DC :** `Get-ADDefaultDomainPasswordPolicy` donne `ComplexityEnabled : True`.

### 8.3 RDP pour le groupe students
Dans **GPO-RDP-Students**, liée à l'OU `Computers` :
1. *Admin Templates > Windows Components > Remote Desktop Services > Remote Desktop Session Host > Connections* : **Allow users to connect remotely… = Enabled**.
2. *Windows Settings > Security Settings > Windows Defender Firewall* : règle entrante **TCP 3389 Allow**.
3. *Security Settings > Restricted Groups* : `GROUPE23\students` devient **membre de** *Remote Desktop Users*. Ce groupe local possède déjà le droit *Allow log on through Remote Desktop Services*.

**Vérification sur WKS2301 :**
- **`gpresult /r /scope computer` :** les GPO appliquées sont *GPO-NTP-Clients*, *GPO-RDP-Students* et *Default Domain Policy*.
- **`net localgroup "Remote Desktop Users"` :** le groupe contient `GROUPE23\students`.
- **Service RDP :** `fDenyTSConnections = 0`, la règle de pare-feu de la GPO est active et le port 3389 est en écoute.
- **Depuis le DC :** `Test-NetConnection wks2301.groupe23.lab -Port 3389` renvoie **`TcpTestSucceeded : True`**. Le test traverse les deux VLAN.

---

## 9. Problèmes rencontrés

| Problème | Cause | Solution |
|---|---|---|
| Aucun disque visible pendant l'installation de Windows | Pas de pilote VirtIO SCSI dans Windows | Charger `vioscsi\2k25\amd64` depuis l'ISO virtio |
| `New-ADOrganizationalUnit users` : *name already in use* | Les conteneurs `CN=Users` et `CN=Computers` existent déjà à la racine | Les OU sont placées sous l'OU parente `Groupe23` |
| DC en profil réseau **Public** après redémarrage | Le service NLA démarre avant qu'AD soit prêt et ne détecte pas le domaine | Registre `NlaSvc\Parameters\AlwaysExpectDomainController = 1`, DNS du DC = sa propre IP, puis désactiver et réactiver la carte → *DomainAuthenticated* |
| Client du VLAN 231 sans adresse | Le broadcast DHCP ne traverse pas pfSense | **Relais DHCP** sur VMCLIENTS vers `10.23.0.10`, et DHCP de pfSense désactivé |
| Mot de passe root de hyps2301 refusé | Il avait été changé le 21/11 pendant le labo 2 | Remis à la valeur convenue par le groupe |

---

## 10. Questions

### 1. Que signifie « FSMO » ? Concept associé
**FSMO = *Flexible Single Master Operations*.** Dans AD, la plupart des modifications peuvent être faites sur **n'importe quel** contrôleur de domaine : c'est la réplication *multi-maître*. Certaines opérations seraient dangereuses si deux DC les faisaient en même temps. Elles sont donc confiées à **un seul DC à la fois**, le détenteur du rôle. Ce rôle peut être transféré à un autre DC, d'où le mot « flexible ». Il existe 5 rôles :

| Rôle | Portée | Fonction |
|---|---|---|
| **Schema Master** | forêt | seul DC autorisé à modifier le schéma AD |
| **Domain Naming Master** | forêt | ajout et suppression de domaines dans la forêt |
| **RID Master** | domaine | distribue des blocs de RID aux DC, pour créer des SID uniques |
| **PDC Emulator** | domaine | référence horaire du domaine (d'où notre GPO NTP), changements de mot de passe prioritaires, verrouillage des comptes |
| **Infrastructure Master** | domaine | tient à jour les références vers des objets d'autres domaines |

Ici, DCS2301 est le seul DC : il détient les 5 rôles (`netdom query fsmo`).

### 2. Qu'est-ce qu'une GPO ? À quoi sert-elle ?
Une **GPO (*Group Policy Object*)** est un ensemble de paramètres de configuration :
- côté **Ordinateur**, appliqués au démarrage de la machine ;
- côté **Utilisateur**, appliqués à l'ouverture de session.

Elle est stockée à deux endroits : dans l'AD (le *Group Policy Container*) et dans `SYSVOL` (le *Group Policy Template*). On la **lie** à un site, au domaine ou à une OU. Les machines et utilisateurs concernés l'appliquent dans l'ordre **L**ocale → **S**ite → **D**omaine → **OU** : en cas de conflit, la dernière appliquée l'emporte.

Elle sert à **administrer de façon centralisée et uniforme** tout un parc : sécurité (mots de passe, pare-feu, droits), configuration (heure, RDP, registre), déploiement de logiciels, scripts, restrictions…

### 3. Groupe de sécurité ou de distribution ? Étendues d'un groupe de sécurité
- **Groupe de sécurité :** il possède un **SID**. On peut donc l'utiliser pour donner des **droits et permissions** (ACL sur des fichiers ou des partages, droits utilisateur, filtrage de GPO). Il peut aussi servir de liste de diffusion.
- **Groupe de distribution :** il n'a **pas de SID utilisable pour la sécurité**. Il sert uniquement de **liste de diffusion e-mail** (Exchange) et ne peut pas recevoir de permissions.

**Étendues d'un groupe de sécurité :**

| Étendue | Membres possibles | Utilisable pour donner des droits sur… |
|---|---|---|
| **Domaine local** | comptes et groupes de n'importe quel domaine de la forêt (ou approuvé), groupes universels et globaux | des ressources **de son propre domaine** uniquement |
| **Globale** | comptes et groupes globaux **de son propre domaine** | des ressources de **n'importe quel domaine** de la forêt ou approuvé |
| **Universelle** | comptes, groupes globaux et universels de **n'importe quel domaine de la forêt** | des ressources de **toute la forêt** (stockés dans le catalogue global) |

**Bonne pratique AGDLP :**
- les comptes (**A**ccounts) vont dans des groupes **G**lobaux, organisés par rôle (ex. `students`) ;
- ces groupes globaux vont dans des groupes **D**omaine **L**ocal, organisés par ressource ;
- et ce sont ces groupes de domaine local qui reçoivent les **P**ermissions.
