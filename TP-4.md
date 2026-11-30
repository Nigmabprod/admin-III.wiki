<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Wiki – Labo 4 : Active Directory – rôles FSMO</h1>
<p><strong>Groupe 23</strong> · Cours d'administration réseau · Date : 29/11/2026</p>
<hr>
<h2>Sommaire</h2>
<ol>
<li><a href="https://claude.ai/chat/35224d07-6449-47d7-870b-d644aeeceb59#1-contexte-et-environnement">Contexte et environnement</a></li>
<li><a href="https://claude.ai/chat/35224d07-6449-47d7-870b-d644aeeceb59#2-pr%C3%A9requis--second-contr%C3%B4leur-et-second-domaine">Prérequis : second contrôleur et second domaine</a></li>
<li><a href="https://claude.ai/chat/35224d07-6449-47d7-870b-d644aeeceb59#3-rappel--les-5-r%C3%B4les-fsmo">Rappel : les 5 rôles FSMO</a></li>
<li><a href="https://claude.ai/chat/35224d07-6449-47d7-870b-d644aeeceb59#4-sc%C3%A9nario-1--schema-master">Scénario 1 : Schema Master</a></li>
<li><a href="https://claude.ai/chat/35224d07-6449-47d7-870b-d644aeeceb59#5-sc%C3%A9nario-2--domain-naming-master">Scénario 2 : Domain Naming Master</a></li>
<li><a href="https://claude.ai/chat/35224d07-6449-47d7-870b-d644aeeceb59#6-sc%C3%A9nario-3--rid-master">Scénario 3 : RID Master</a></li>
<li><a href="https://claude.ai/chat/35224d07-6449-47d7-870b-d644aeeceb59#7-sc%C3%A9nario-4--pdc-emulator">Scénario 4 : PDC Emulator</a></li>
<li><a href="https://claude.ai/chat/35224d07-6449-47d7-870b-d644aeeceb59#8-sc%C3%A9nario-5--infrastructure-master">Scénario 5 : Infrastructure Master</a></li>
<li><a href="https://claude.ai/chat/35224d07-6449-47d7-870b-d644aeeceb59#9-failover--transfert-de-deux-r%C3%B4les">Failover : transfert de deux rôles</a></li>
<li><a href="https://claude.ai/chat/35224d07-6449-47d7-870b-d644aeeceb59#10-proc%C3%A9dure--transf%C3%A9rer-ou-saisir-les-r%C3%B4les-fsmo">Procédure : transférer ou saisir les rôles FSMO</a></li>
<li><a href="https://claude.ai/chat/35224d07-6449-47d7-870b-d644aeeceb59#11-questions">Questions</a></li>
</ol>
<hr>
<h2>1. Contexte et environnement</h2>

Élément | Valeur
-- | --
Hyperviseurs | hyps2301 et hyps2302 (cluster Proxmox cluster-23)
Contrôleur de domaine 1 | dcs2301 (VM 200) – IP : <IP>
Contrôleur de domaine 2 | wks2301 (VM 201), ancien client promu – IP : <IP>
Serveur du domaine enfant | <nom> (VM <id>) – IP : <IP>
Domaine racine | <DOMAINE>.lab
Domaine enfant | <enfant>.<DOMAINE>.lab
Système | Windows Server 2025


<h3>11.2 Quelles stratégies pour minimiser ces impacts ?</h3>
<ul>
<li><strong>Au moins deux contrôleurs par domaine</strong>, et savoir où se trouvent les rôles (<code>netdom query fsmo</code> documenté et à jour).</li>
<li><strong>Sauvegarder</strong> régulièrement l'<em>System State</em> de chaque contrôleur, et tester la restauration.</li>
<li><strong>Surveiller</strong> la santé de l'annuaire : <code>dcdiag</code>, <code>repadmin /replsummary</code>, alertes sur les événements de réplication et de RID.</li>
<li><strong>Bien placer les rôles</strong> : PDC Emulator et RID Master sur le contrôleur le plus fiable et bien connecté ; les placer sur le même contrôleur ; Infrastructure Master sur un contrôleur qui n'est <strong>pas</strong> Catalogue global, sauf si tous le sont ; Schema et Domain Naming sur un contrôleur du domaine racine.</li>
<li><strong>Temps fiable</strong> : configurer le PDC Emulator du domaine racine sur une source NTP externe fiable.</li>
<li><strong>Procédure écrite</strong> de transfert et de saisie (section 10), connue des administrateurs, avec exercices réguliers.</li>
<li><strong>Transférer</strong> les rôles avant toute maintenance planifiée, et <strong>ne saisir</strong> qu'en cas de perte définitive.</li>
<li><strong>Virtualisation</strong> : si les contrôleurs sont des VM, éviter de restaurer un snapshot d'un contrôleur (risque de désynchronisation de la réplication, ou USN rollback) ; répartir les contrôleurs sur des hyperviseurs différents, comme avec le cluster <code>cluster-23</code>.</li>
</ul>
<hr>
<p><em>Fin du wiki.</em></p></body></html><!--EndFragment-->
</body>
</html># Wiki – Labo 4 : Active Directory – rôles FSMO

**Groupe 23** · Cours d'administration réseau · Date : ____ /____ /2026

> **Note.** Les sections « Résultat attendu » décrivent le comportement attendu. Remplacez les valeurs entre `< >` par celles de votre environnement.

---

## Sommaire

1. [[Contexte et environnement](https://claude.ai/chat/35224d07-6449-47d7-870b-d644aeeceb59#1-contexte-et-environnement)](#1-contexte-et-environnement)
2. [[Prérequis : second contrôleur et second domaine](https://claude.ai/chat/35224d07-6449-47d7-870b-d644aeeceb59#2-pr%C3%A9requis--second-contr%C3%B4leur-et-second-domaine)](#2-prérequis--second-contrôleur-et-second-domaine)
3. [[Rappel : les 5 rôles FSMO](https://claude.ai/chat/35224d07-6449-47d7-870b-d644aeeceb59#3-rappel--les-5-r%C3%B4les-fsmo)](#3-rappel--les-5-rôles-fsmo)
4. [[Scénario 1 : Schema Master](https://claude.ai/chat/35224d07-6449-47d7-870b-d644aeeceb59#4-sc%C3%A9nario-1--schema-master)](#4-scénario-1--schema-master)
5. [[Scénario 2 : Domain Naming Master](https://claude.ai/chat/35224d07-6449-47d7-870b-d644aeeceb59#5-sc%C3%A9nario-2--domain-naming-master)](#5-scénario-2--domain-naming-master)
6. [[Scénario 3 : RID Master](https://claude.ai/chat/35224d07-6449-47d7-870b-d644aeeceb59#6-sc%C3%A9nario-3--rid-master)](#6-scénario-3--rid-master)
7. [[Scénario 4 : PDC Emulator](https://claude.ai/chat/35224d07-6449-47d7-870b-d644aeeceb59#7-sc%C3%A9nario-4--pdc-emulator)](#7-scénario-4--pdc-emulator)
8. [[Scénario 5 : Infrastructure Master](https://claude.ai/chat/35224d07-6449-47d7-870b-d644aeeceb59#8-sc%C3%A9nario-5--infrastructure-master)](#8-scénario-5--infrastructure-master)
9. [[Failover : transfert de deux rôles](https://claude.ai/chat/35224d07-6449-47d7-870b-d644aeeceb59#9-failover--transfert-de-deux-r%C3%B4les)](#9-failover--transfert-de-deux-rôles)
10. [[Procédure : transférer ou saisir les rôles FSMO](https://claude.ai/chat/35224d07-6449-47d7-870b-d644aeeceb59#10-proc%C3%A9dure--transf%C3%A9rer-ou-saisir-les-r%C3%B4les-fsmo)](#10-procédure--transférer-ou-saisir-les-rôles-fsmo)
11. [[Questions](https://claude.ai/chat/35224d07-6449-47d7-870b-d644aeeceb59#11-questions)](#11-questions)

---

## 1. Contexte et environnement

| Élément | Valeur |
|---|---|
| Hyperviseurs | `hyps2301` et `hyps2302` (cluster Proxmox `cluster-23`) |
| Contrôleur de domaine 1 | `dcs2301` (VM 200) – IP : `<IP>` |
| Contrôleur de domaine 2 | `wks2301` (VM 201), ancien client promu – IP : `<IP>` |
| Serveur du domaine enfant | `<nom>` (VM `<id>`) – IP : `<IP>` |
| Domaine racine | `<DOMAINE>.lab` |
| Domaine enfant | `<enfant>.<DOMAINE>.lab` |
| Système | Windows Server 2025 |

**Accès** : Bureau à distance vers le rebond `193.190.65.82:33895`, puis l'interface Proxmox `https://172.31.80.23:8006`, et console de chaque VM (ou RDP vers leur IP).

---

## 2. Prérequis : second contrôleur et second domaine

### 2.1 État de départ

Sur `dcs2301`, dans PowerShell (administrateur) :

```powershell
netdom query fsmo
Get-ADForest | Select SchemaMaster, DomainNamingMaster
Get-ADDomain | Select DNSRoot, NetBIOSName, PDCEmulator, RIDMaster, InfrastructureMaster
```

### 2.2 Promouvoir `wks2301` en second contrôleur du domaine racine

Sur `wks2301` (déjà membre du domaine), PowerShell administrateur :

```powershell
Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
Install-ADDSDomainController -DomainName "<DOMAINE>.lab" -InstallDns `
  -Credential (Get-Credential) `
  -SafeModeAdministratorPassword (Read-Host -AsSecureString "Mot de passe DSRM") -Force
```

- Compte demandé : administrateur du domaine (`<DOMAINE>\Administrator`).
- Le mot de passe DSRM est nouveau : le noter en lieu sûr.
- La machine redémarre seule.

Vérification (sur les deux contrôleurs) :

```powershell
Get-ADDomainController -Filter * | Select Name, IPv4Address, IsGlobalCatalog
dcdiag /test:replications
repadmin /replsummary
```

### 2.3 Créer un second domaine dans la forêt (domaine enfant)

Nécessaire pour le scénario « Infrastructure Master ». Sur un **3ᵉ Windows Server** (disque de 50 Go maximum, pilotes virtio, IP fixe, DNS = `dcs2301`) :

```powershell
Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
Install-ADDSDomain -NewDomainName "<enfant>" -ParentDomainName "<DOMAINE>.lab" `
  -DomainType ChildDomain -NewDomainNetbiosName "<ENFANT>" -InstallDns `
  -Credential (Get-Credential) `
  -SafeModeAdministratorPassword (Read-Host -AsSecureString "Mot de passe DSRM") -Force
```

Vérification : `Get-ADForest | Select Domains`.

---

## 3. Rappel : les 5 rôles FSMO

FSMO = *Flexible Single Master Operations* : certaines opérations ne peuvent pas être faites par n'importe quel contrôleur de domaine, car elles exigent **un seul maître** pour éviter des conflits.

| Rôle | Portée | Rôle en une phrase |
|---|---|---|
| **Schema Master** | Forêt (1 seul) | Seul contrôleur qui peut modifier le schéma (classes et attributs) |
| **Domain Naming Master** | Forêt (1 seul) | Ajoute ou supprime des domaines dans la forêt |
| **RID Master** | Domaine | Distribue aux contrôleurs des lots d'identifiants relatifs (RID) pour créer des SID uniques |
| **PDC Emulator** | Domaine | Source de temps, traite les changements de mots de passe et les verrouillages, cible par défaut des GPO |
| **Infrastructure Master** | Domaine | Met à jour les références vers des objets d'autres domaines |

---

## 4. Scénario 1 : Schema Master

**Hypothèse** : le contrôleur qui détient le Schema Master est éteint.

### Actions

1. Identifier le détenteur : `Get-ADForest | Select SchemaMaster`.
2. Éteindre ce contrôleur : `Stop-Computer -Force` (ou *Shutdown* sur Proxmox).
3. Depuis l'**autre** contrôleur, ouvrir `adsiedit.msc` > *Connexion* > contexte de nommage **Schema**.
4. Essayer de créer un nouvel attribut : clic droit sur `CN=Schema,CN=Configuration,…` > *New* > *Object* > `attributeSchema`.

### Résultat attendu

La création échoue : une erreur indique que le serveur est indisponible ou refuse l'opération.

### Explication

Le schéma n'est modifiable que sur **un seul** contrôleur, le Schema Master. S'il est éteint, personne d'autre ne peut écrire dans le schéma. Les autres copies sont en lecture seule pour le schéma, et les utilisateurs ne sont pas gênés tant qu'aucune modification n'est requise (par exemple l'installation d'Exchange ou l'ajout d'un attribut).

### Retour à la normale

Rallumer le contrôleur et vérifier : `dcdiag /test:replications`.

---

## 5. Scénario 2 : Domain Naming Master

**Hypothèse** : le contrôleur qui détient le Domain Naming Master est éteint.

### Actions

1. Identifier le détenteur : `Get-ADForest | Select DomainNamingMaster`.
2. Éteindre ce contrôleur.
3. Depuis l'autre contrôleur, tenter d'ajouter un domaine à la forêt avec l'outil *Active Directory Domains and Trusts* (`domain.msc`), ou en essayant la promotion d'un nouveau domaine :

```powershell
Install-ADDSDomain -NewDomainName "test" -ParentDomainName "<DOMAINE>.lab" -DomainType ChildDomain -WhatIf
```

### Résultat attendu

L'opération échoue : le maître de nommage de domaine est injoignable.

### Explication

Seul le Domain Naming Master peut **ajouter ou supprimer** des domaines (et des partitions d'application) dans la forêt. Cela garantit l'unicité des noms de domaine. Le fonctionnement quotidien n'est pas affecté.

---

## 6. Scénario 3 : RID Master

**Hypothèse** : le contrôleur qui détient le RID Master est éteint.

### Actions

1. Identifier le détenteur : `Get-ADDomain | Select RIDMaster`.
2. Éteindre ce contrôleur.
3. Depuis l'autre contrôleur, créer dix utilisateurs avec *Active Directory Users and Computers* (`dsa.msc`) ou en PowerShell :

```powershell
1..10 | ForEach-Object {
  New-ADUser -Name "TestRID$_" -SamAccountName "TestRID$_" -Enabled $false `
    -Path "OU=users,DC=<DOMAINE>,DC=lab"
}
```

4. Vérifier l'état du gestionnaire de RID :

```powershell
dcdiag /test:ridmanager /v
```

### Résultat attendu

En pratique, **les dix utilisateurs se créent sans erreur** : chaque contrôleur garde un lot de RID en réserve (500 par défaut). L'échec n'apparaîtrait qu'une fois ce lot épuisé, sans possibilité d'en obtenir un nouveau tant que le RID Master est éteint. `dcdiag` signale en revanche un problème de contact avec le RID Master.

### Explication

Pour créer un utilisateur, un groupe ou un ordinateur, le contrôleur doit lui donner un SID unique (SID du domaine + RID). Le RID Master distribue les lots de RID. Sans lui, l'impact est **différé** : il ne se voit qu'à l'épuisement du lot.

---

## 7. Scénario 4 : PDC Emulator

**Hypothèse** : le contrôleur qui détient le PDC Emulator est éteint.

### Actions

1. Identifier le détenteur : `Get-ADDomain | Select PDCEmulator`.
2. Éteindre ce contrôleur.
3. Depuis l'autre contrôleur, changer le mot de passe d'un utilisateur de test :

```powershell
Set-ADAccountPassword -Identity "<utilisateur>" -Reset -NewPassword (Read-Host -AsSecureString "Nouveau mot de passe")
```

4. Vérifier la propagation : se connecter avec ce compte sur `wks2301` ou sur le poste client, puis consulter `repadmin /replsummary`.
5. Observer l'heure du domaine : `w32tm /query /status`.
6. Ouvrir la console de gestion des GPO (`gpmc.msc`) et modifier une stratégie : noter les avertissements éventuels, car la console cible par défaut le PDC Emulator.

### Résultat attendu

Le changement de mot de passe réussit sur le contrôleur restant, mais la réplication « urgente » vers le PDC échoue puisqu'il est éteint. La console GPO signale que le PDC Emulator est indisponible.

### Explication

Le PDC Emulator reçoit en priorité les changements de mot de passe, traite les verrouillages de comptes, sert de source de temps du domaine et est le contrôleur ciblé par défaut pour les GPO. S'il est éteint, ces fonctions sont dégradées, et c'est le rôle dont la panne est **la plus visible** pour les utilisateurs.

---

## 8. Scénario 5 : Infrastructure Master

**Hypothèse** : le contrôleur qui détient l'Infrastructure Master est éteint.

### Actions

1. Identifier le détenteur : `Get-ADDomain | Select InfrastructureMaster`.
2. Éteindre ce contrôleur.
3. Déplacer un objet (un utilisateur) **entre les deux domaines** de la forêt :

```powershell
Move-ADObject -Identity "CN=<utilisateur>,OU=users,DC=<DOMAINE>,DC=lab" `
  -TargetPath "OU=<ou>,DC=<enfant>,DC=<DOMAINE>,DC=lab" `
  -Server "<DC_du_domaine_source>" -TargetServer "<DC_du_domaine_cible>"
```

Si l'erreur indique un contrôleur inadapté, essayer avec le RID Master du domaine source en `-Server`.

4. Vérifier les références : `adsiedit.msc` > contexte du domaine > l'objet déplacé, attributs `distinguishedName`, `objectSid`, `memberOf` / `member`.

### Résultat attendu

Le déplacement peut réussir. Les références croisées (par exemple l'appartenance à un groupe de l'autre domaine) peuvent rester anciennes ou s'afficher en SID.

### Explication, et précision importante

L'Infrastructure Master met à jour les références vers des objets d'**autres domaines** (objets fantômes, *phantoms*). **Si tous les contrôleurs du domaine sont Catalogue global (GC)**, ce rôle n'a presque aucun effet visible, car chaque contrôleur connaît déjà les objets de la forêt. Il faut l'indiquer dans les observations : vérifier avec `Get-ADDomainController -Filter * | Select Name, IsGlobalCatalog`.

---

## 9. Failover : transfert de deux rôles

**Rôles choisis** : `<ex. PDCEmulator et RIDMaster>` → de `dcs2301` vers `wks2301`.

### 9.1 Avant

```powershell
netdom query fsmo
dcdiag /test:replications
repadmin /replsummary
```

### 9.2 Transfert (PowerShell)

À lancer sur le contrôleur de destination, ou avec `-Identity` :

```powershell
Move-ADDirectoryServerOperationMasterRole -Identity "wks2301" `
  -OperationMasterRole PDCEmulator, RIDMaster -Confirm:$false
```

Noms de rôles : `PDCEmulator`, `RIDMaster`, `InfrastructureMaster`, `SchemaMaster`, `DomainNamingMaster`.

### 9.3 Après

```powershell
netdom query fsmo
Get-ADDomain | Select PDCEmulator, RIDMaster
```

---

## 10. Procédure : transférer ou saisir les rôles FSMO

*Procédure à l'usage de tout administrateur système.*

### 10.1 Quand l'utiliser

- **Transfert** (méthode normale) : les deux contrôleurs sont allumés et en bonne santé, par exemple avant une maintenance ou le retrait d'un serveur.
- **Saisie** (*seize*) : le détenteur est **définitivement** hors service.

### 10.2 Pré-vérifications

1. Les deux contrôleurs sont allumés et la réplication est saine :
   ```powershell
   repadmin /replsummary
   dcdiag /test:replications
   ```
2. Repérer les détenteurs actuels : `netdom query fsmo`.
3. Disposer d'un compte avec les droits nécessaires : Domain Admins, et **Schema Admins** et **Enterprise Admins** pour les rôles de la forêt.
4. Sauvegarder l'*System State* du contrôleur détenteur.

### 10.3 Transfert avec PowerShell (recommandé)

```powershell
Move-ADDirectoryServerOperationMasterRole -Identity "<DC_destination>" `
  -OperationMasterRole <PDCEmulator|RIDMaster|InfrastructureMaster|SchemaMaster|DomainNamingMaster> `
  -Confirm:$false
```

Pour transférer les cinq rôles : `-OperationMasterRole 0,1,2,3,4`.

### 10.4 Transfert avec les consoles graphiques

| Rôle | Console |
|---|---|
| RID, PDC, Infrastructure | `dsa.msc` > clic droit sur le domaine > *Operations Masters* > onglet du rôle > **Change** |
| Domain Naming | `domain.msc` > clic droit sur la racine > *Operations Master* > **Change** |
| Schema | `regsvr32 schmmgmt.dll`, puis console *Active Directory Schema* > clic droit > *Operations Master* > **Change** |

Se connecter d'abord au contrôleur de **destination** dans la console.

### 10.5 Saisie (détenteur définitivement hors service)

```powershell
Move-ADDirectoryServerOperationMasterRole -Identity "<DC_destination>" `
  -OperationMasterRole <rôle> -Force
```

Ou avec `ntdsutil` :

```
ntdsutil
roles
connections
connect to server <DC_destination>
quit
seize PDC            (ou: seize RID master, seize infrastructure master, seize schema master, seize naming master)
quit
quit
```

> ⚠️ Après une saisie, l'ancien contrôleur **ne doit jamais être remis en ligne** tel quel : il faut le réinstaller, ou nettoyer ses métadonnées de l'annuaire.

### 10.6 Vérifications après l'opération

```powershell
netdom query fsmo
dcdiag
repadmin /replsummary
w32tm /query /status
```

Si le PDC Emulator a changé, vérifier aussi la source de temps : sur le nouveau PDC, la synchronisation vers une source externe (`w32tm /config /manualpeerlist:"<serveur NTP>" /syncfromflags:manual /update`).

### 10.7 Sécurité

Documenter chaque opération (date, qui, pourquoi, ancien et nouveau détenteur) et prévenir les équipes concernées.

---

## 11. Questions

### 11.1 Quels sont les impacts de la panne de chaque rôle FSMO ?

| Rôle | Impact immédiat | Impact à moyen terme | Urgence |
|---|---|---|---|
| **Schema Master** | Aucun pour les utilisateurs | Impossible de modifier le schéma (nouvel attribut, installation d'Exchange, mise à niveau du schéma) | Faible |
| **Domain Naming Master** | Aucun pour les utilisateurs | Impossible d'ajouter ou de supprimer un domaine ou une partition d'application dans la forêt | Faible |
| **RID Master** | Aucun tant que les contrôleurs ont des RID en réserve | Quand le lot est épuisé, plus de création d'utilisateurs, groupes et ordinateurs. Déplacements entre domaines impossibles | Moyenne |
| **PDC Emulator** | Visible : synchronisation de l'heure du domaine, changements de mot de passe non répliqués en urgence, verrouillages de comptes mal pris en compte, outils GPO ciblant le PDC | Dérive d'horloge (Kerberos refuse les écarts de plus de 5 minutes par défaut), authentifications échouant | Élevée |
| **Infrastructure Master** | Peu de choses visibles | Références vers des objets d'autres domaines obsolètes (noms remplacés par des SID), sauf si tous les contrôleurs sont Catalogue global | Faible |

### 11.2 Quelles stratégies pour minimiser ces impacts ?

- **Au moins deux contrôleurs par domaine**, et savoir où se trouvent les rôles (`netdom query fsmo` documenté et à jour).
- **Sauvegarder** régulièrement l'*System State* de chaque contrôleur, et tester la restauration.
- **Surveiller** la santé de l'annuaire : `dcdiag`, `repadmin /replsummary`, alertes sur les événements de réplication et de RID.
- **Bien placer les rôles** : PDC Emulator et RID Master sur le contrôleur le plus fiable et bien connecté ; les placer sur le même contrôleur ; Infrastructure Master sur un contrôleur qui n'est **pas** Catalogue global, sauf si tous le sont ; Schema et Domain Naming sur un contrôleur du domaine racine.
- **Temps fiable** : configurer le PDC Emulator du domaine racine sur une source NTP externe fiable.
- **Procédure écrite** de transfert et de saisie (section 10), connue des administrateurs, avec exercices réguliers.
- **Transférer** les rôles avant toute maintenance planifiée, et **ne saisir** qu'en cas de perte définitive.
- **Virtualisation** : si les contrôleurs sont des VM, éviter de restaurer un snapshot d'un contrôleur (risque de désynchronisation de la réplication, ou USN rollback) ; répartir les contrôleurs sur des hyperviseurs différents, comme avec le cluster `cluster-23`.

---

*Fin du wiki.*