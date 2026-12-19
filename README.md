# Veeam Backup & Replication sous VMware vSphere

> Laboratoire complet de sauvegarde et de restauration : 6 machines virtuelles, règle 3-2-1 et 9 tests de restauration.

![Veeam](https://img.shields.io/badge/Veeam-13.2-00B336) ![ESXi](https://img.shields.io/badge/VMware%20ESXi-8.0%20U3-607078) ![Windows Server](https://img.shields.io/badge/Windows%20Server-2022-0078D4) ![Ubuntu](https://img.shields.io/badge/Ubuntu-22.04-E95420)

## Objectif

Concevoir, déployer et valider une solution de sauvegarde pour un environnement virtualisé : sauvegarde quotidienne, copie hors production, restauration complète, Instant Recovery, restauration de fichiers et d'objets Active Directory.

## Architecture

![Architecture](images/architecture.png)

| Machine | Rôle | Système | vCPU | RAM | Hébergement |
|---|---|---|---|---|---|
| ESXi01 | Hôte de virtualisation (imbriqué) | VMware ESXi 8.0 U3 | 4 | 16 Go | Workstation |
| VCSA01 | vCenter (optionnel) | vCenter Server Appliance 8.0 | 2 | 14 Go | Workstation |
| VEEAM01 | Serveur de sauvegarde | Windows Server 2022 | 4 | 8 Go | Workstation |
| REPO01 | Dépôt de sauvegarde (ReFS) | Windows Server 2022 | 2 | 4 Go | Workstation |
| SRV-AD | Active Directory + DNS | Windows Server 2022 | 2 | 4 Go | ESXi01 |
| SRV-WEB | Apache + MariaDB | Ubuntu Server 22.04 | 1 | 2 Go | ESXi01 |

Réseau privé `192.168.100.0/24` (VMnet3), domaine `lab.local`. Le serveur Veeam et le dépôt sont placés hors de l'hôte ESXi qu'ils protègent, pour séparer les domaines de panne.

## Prérequis

- PC avec VMware Workstation Pro, virtualisation matérielle activée
- 48 Go de RAM (scénario complet) ou 32 Go (sans vCenter), SSD de 1 To recommandé
- ISO : ESXi 8.0 U3, Windows Server 2022, Ubuntu Server 22.04, Veeam Backup & Replication 13, licence d'essai Veeam

## Déroulé du projet

1. Réseau VMnet3 dans Workstation
2. ESXi01 et datastore DS-PROD
3. SRV-AD : domaine `lab.local`, DNS, enregistrements directs et inverses
4. SRV-WEB : Apache, MariaDB, IP fixe avec Netplan
5. REPO01 : disque de 200 Go en ReFS (clusters de 64 Ko)
6. VEEAM01 : installation de Veeam Backup & Replication
7. Configuration de Veeam : hôte ESXi, dépôt, job, copie
8. Tests de sauvegarde et de restauration

## Exemples de commandes

Création du domaine Active Directory (SRV-AD) :

```powershell
Install-WindowsFeature AD-Domain-Services, DNS -IncludeManagementTools
Install-ADDSForest -DomainName "lab.local" -DomainNetbiosName "LAB"
```

Redirecteur DNS pour l'accès Internet :

```powershell
Add-DnsServerForwarder -IPAddress 192.168.100.2, 8.8.8.8
```

Préparation du disque de sauvegarde (REPO01) :

```powershell
New-Partition -DiskNumber 1 -UseMaximumSize -DriveLetter F
Format-Volume -DriveLetter F -FileSystem ReFS -AllocationUnitSize 65536 -NewFileSystemLabel "Backups"
New-Item -Path F:\Backups -ItemType Directory
```

Contrôle de la console Veeam (VEEAM01) :

```powershell
Get-Service "Veeam*", "postgres*" | Format-Table Name, Status
Test-NetConnection 127.0.0.1 -Port 9392
```

## Politique de sauvegarde

| Paramètre | Valeur |
|---|---|
| Job | `JOB-PROD-QUOTIDIEN` : SRV-AD et SRV-WEB |
| Dépôt | `REPO-PRINCIPAL` (REPO01, ReFS) |
| Rétention | 14 points de restauration |
| Mode | Incrémentale progressive, complète synthétique hebdomadaire |
| Copie | `JOB-COPIE-GFS` (règle 3-2-1) |

## Tests réalisés

| N° | Test | Statut |
|---|---|---|
| T1 | Sauvegarde complète initiale | Validé |
| T2 | Sauvegarde incrémentale | Validé |
| T3 | Restauration complète de SRV-WEB | Validé |
| T4 | Instant Recovery de SRV-AD | Validé |
| T5 | Restauration d'un fichier supprimé | Validé |
| T6 | Restauration d'un objet Active Directory | Validé |
| T7 | Job de copie | Validé |
| T8 | Rapport de fin de job | Validé |
| T9 | Simulation d'un échec | Validé |

## Incidents rencontrés et leçons

| Incident | Cause | Solution |
|---|---|---|
| Console Veeam inaccessible | 1 Go de RAM au lieu de 8 Go : PostgreSQL arrêté | Passer VEEAM01 à 8 Go |
| `apt update` en échec | Pas de redirecteur DNS sur SRV-AD | `Add-DnsServerForwarder` |
| Échec DNS au test réseau d'ESXi | SRV-AD pas encore déployé | Comportement attendu |
| Avertissement Open vSwitch (Netplan) | Service non utilisé | Sans gravité |

## Documentation

Le rapport complet de 46 pages (installation, commandes, tests, incidents, annexes) est dans [Rapport_Veeam Backup.pdf].

## Limites et perspectives

- Essai Veeam valable jusqu'au 13 janvier 2027
- Déployer VCSA01 et passer en scénario vCenter
- Sauvegarde immuable (dépôt Linux durci), SureBackup, chiffrement

## Sécurité

Aucun mot de passe ni licence n'est publié dans ce dépôt. Le laboratoire est isolé sur un réseau privé et ne doit pas être utilisé tel quel en production.

## Auteur

[Ayoub AWWALE BILE] · [Profil LinkedIn:Ayoub Awwale Bile] 

Un grand merci à M. Massamba LO pour son accompagnement, sa rigueur et ses conseils précieux tout au long de ce projet. Ce travail n'aurait pas la même qualité sans son soutien. 🙏

## Licence

MIT (documentation et scripts) ; Veeam, VMware et Microsoft restent soumis à leurs licences respectives.
