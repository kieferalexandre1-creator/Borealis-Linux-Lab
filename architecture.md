# Architecture du laboratoire Borealis

## Vue d'ensemble

> **État actuel** : seul BOREALIS-SRV01 est déployé. BOREALIS-CTL (chapitre 7) et BOREALIS-SRV02 (chapitre 8) sont prévus ; ce schéma montre l'architecture **cible**.

```mermaid
flowchart TB
    PC["Poste admin Windows<br/>clé SSH ED25519"]
    subgraph LAB["Réseau du lab · 192.168.56.0/24 (VirtualBox, réseau privé hôte)"]
        CTL["BOREALIS-CTL · .32<br/>Ansible · tests"]
        SRV01["BOREALIS-SRV01 · .30<br/>droits · SSH durci · UFW · fail2ban<br/>journaux · supervision · sauvegarde"]
        subgraph SRV02["BOREALIS-SRV02 · .31"]
            DK["Docker"]
            WEB["Conteneur borealis-web<br/>nginx non root · lecture seule"]
        end
    end
    PC -- "SSH 22 (clé)" --> CTL
    PC -- "SSH 22 (clé)" --> SRV01
    PC -- "HTTP 8080" --> WEB
    CTL -- "SSH 22 · Ansible" --> SRV01
    CTL -- "SSH 22 · Ansible" --> SRV02
    DK --> WEB
```

## Adressage

| Machine | Adresse | Rôle | Système |
|---|---|---|---|
| Poste admin | `192.168.56.1` | Administration (Windows) | Windows |
| `BOREALIS-SRV01` | `192.168.56.30` | Serveur principal | Debian 13 |
| `BOREALIS-SRV02` | `192.168.56.31` | Services conteneurisés | Debian 13 |
| `BOREALIS-CTL` | `192.168.56.32` | Contrôle Ansible et tests | Debian 13 |

## Flux autorisés

| Source | Destination | Port | Pourquoi |
|---|---|---|---|
| `192.168.56.0/24` | tous les serveurs | 22/tcp | Administration SSH par clé (UFW) |
| `192.168.56.0/24` | SRV02 | 8080/tcp | Service web conteneurisé |
| tout le reste | tous les serveurs | * | **refusé** par défaut (UFW `deny incoming`) |

## Couches de sécurité

| Couche | Mesure |
|---|---|
| Réseau | UFW en refus par défaut, SSH limité au réseau d'administration |
| Accès | Clé ED25519 uniquement, root interdit, `AllowGroups borealis-admin`, 3 tentatives max |
| Anti-force brute | fail2ban : bannissement 1 h après 5 échecs en 10 min |
| Droits | Groupes métier, SetGID, moindre privilège, tests négatifs |
| Conteneur | Non root, lecture seule, `cap_drop: ALL`, `no-new-privileges`, mémoire limitée |
| Traçabilité | journald persistant, journaux des scripts avec rotation |
| Continuité | Sauvegarde nocturne de `/srv/borealis` vérifiée par SHA-256, rotation 7 jours |
| Contrôle | Playbook de conformité, tests automatisés, audit Lynis, contrôle qualité du code (CI) |
