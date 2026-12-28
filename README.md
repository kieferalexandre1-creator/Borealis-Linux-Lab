# Borealis Linux Lab · Administration & sécurisation Linux

**Alexandre Kiefer** · Technicien support, systèmes & réseaux, orienté cybersécurité
📍 Savigny-sur-Orge, Île-de-France · 🔗 [Portfolio](https://kieferalexandre1-creator.github.io/) · [LinkedIn](https://www.linkedin.com/in/alexandre-kiefer-847334282/) · [GitHub](https://github.com/kieferalexandre1-creator)

[![Qualité du code](https://github.com/kieferalexandre1-creator/Borealis-Linux-Lab/actions/workflows/qualite.yml/badge.svg)](https://github.com/kieferalexandre1-creator/Borealis-Linux-Lab/actions/workflows/qualite.yml)
![Statut](https://img.shields.io/badge/Statut-En%20cours%20·%20chapitre%207-22d3ee)
![Docker](https://img.shields.io/badge/Docker-prévu-2496ED?logo=docker&logoColor=white)
![Debian](https://img.shields.io/badge/Debian%2013-Trixie-A81D33?logo=debian&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-121011?logo=gnubash&logoColor=white)
![OpenSSH](https://img.shields.io/badge/OpenSSH-durci-2496ED)
![UFW](https://img.shields.io/badge/UFW-deny%20incoming-3dff9a)
![Ansible](https://img.shields.io/badge/Ansible-en%20cours-EE0000?logo=ansible&logoColor=white)

> [!NOTE]
> **Borealis** est mon laboratoire personnel consacré à l'administration, à la sécurisation et à l'automatisation de serveurs Linux.
> Il fait suite à [Aegis Infra Lab](https://github.com/kieferalexandre1-creator/Aegis-Infra-Lab), qui reproduisait l'infrastructure d'une PME.
> Chaque étape est documentée : commandes, vérifications, problèmes rencontrés et solutions.

---

## Sommaire

1. [Objectifs](#objectifs)
2. [Architecture et feuille de route](#architecture-et-feuille-de-route)
3. [Chapitre 1 · Déploiement de BOREALIS-SRV01](#chapitre-1--déploiement-de-borealis-srv01)
4. [Chapitre 2 · Utilisateurs, groupes et permissions](#chapitre-2--utilisateurs-groupes-et-permissions)
5. [Chapitre 3 · Validation du contrôle d'accès](#chapitre-3--validation-du-contrôle-daccès)
6. [Chapitre 4 · Sécurisation de SSH et pare-feu](#chapitre-4--sécurisation-de-ssh-et-pare-feu)
7. [Chapitre 5 · Journaux et supervision](#chapitre-5--journaux-et-supervision)
8. [Chapitre 6 · Automatisation Bash](#chapitre-6--automatisation-bash)
9. [Chapitre 7 · Ansible (en cours)](#chapitre-7--ansible-en-cours)
10. [Chapitre 8 · Docker](#chapitre-8--docker)
11. [Chapitre 9 · Validation](#chapitre-9--validation)
12. [Chapitre 10 · Procédures et bilan](#chapitre-10--procédures-et-bilan)
13. [Contenu du dépôt](#contenu-du-dépôt)

---

## Objectifs

Construire progressivement un environnement Linux pour pratiquer, sur des machines dédiées :

- 🐧 **Administration Linux** : utilisateurs, permissions, services, processus, stockage
- 🌐 **Réseau** : adressage, services et accès distants
- 🛡️ **Durcissement** : réduction de la surface d'attaque
- 💻 **Bash** : scripts d'administration
- ⚙️ **Ansible** : configurations reproductibles
- 🐳 **Docker** : services conteneurisés
- 🧪 **Validation** : tests positifs et négatifs de chaque mesure

---

## Architecture et feuille de route

| Machine | Système | Rôle | Adresse | Statut |
|---|---|---|---|---|
| `BOREALIS-SRV01` | Debian 13 | Serveur principal · administration et durcissement | `192.168.56.30` | ✅ En service |
| `BOREALIS-SRV02` | Debian 13 | Services et conteneurs | `192.168.56.31` | 🔜 Chapitre 8 |
| `BOREALIS-CTL` | Debian 13 | Administration centralisée · Ansible | `192.168.56.32` | ⏳ Chapitre 7 |

Réseau du laboratoire : `192.168.56.0/24` (réseau privé hôte VirtualBox), administré depuis un poste Windows.
Schéma détaillé, flux autorisés et couches de sécurité : [docs/architecture.md](docs/architecture.md).

<img width="1672" height="941" alt="Schéma réseau Borealis" src="https://github.com/user-attachments/assets/6e91e552-ddd4-44a0-8e07-b15eaa77f5e7" />

| Phase | Objectif | État |
|---|---|---|
| 01 · Conception | Objectifs et architecture | ✅ Terminé |
| 02 · Déploiement | Serveur principal Debian | ✅ Terminé |
| 03 · Administration | Utilisateurs, groupes, permissions | ✅ Terminé |
| 04 · Accès distant | Durcissement SSH, pare-feu UFW | ✅ Terminé |
| 05 · Journaux | journald, suivi SSH, stockage persistant | ✅ Terminé |
| 06 · Scripting | Script de supervision et cron | ✅ Terminé |
| 07 · Ansible | Serveur de contrôle et playbooks | ⏳ En cours |
| 08 · Docker | Services conteneurisés sur SRV02 | 🧰 Playbook prêt |
| 09 · Validation | Tests fonctionnels et de sécurité | 🧰 Tests prêts |
| 10 · Documentation | Procédures et bilan | ⏳ Procédures rédigées, bilan à venir |

---

## Chapitre 1 · Déploiement de BOREALIS-SRV01

### 1.1 Machine virtuelle

| Paramètre | Valeur |
|---|---|
| Nom de la VM | `BOREALIS-SRV01` |
| Hostname | `borealis-srv01` |
| Système | Debian GNU/Linux 13 (Trixie), x86_64 |
| Réseau | `192.168.56.0/24` |
| Adresse IPv4 | `192.168.56.30` |

La VM existait déjà avec une installation Debian de base : je l'ai réutilisée et reconfigurée pour Borealis plutôt que de tout réinstaller.

### 1.2 Nom du serveur

```bash
sudo hostnamectl set-hostname borealis-srv01
hostnamectl
```

La convention `borealis-srvXX` permet d'identifier chaque serveur au premier coup d'œil quand le lab s'agrandit.

### 1.3 Adressage

| Machine | Adresse |
|---|---|
| `BOREALIS-SRV01` | `192.168.56.30` |
| `BOREALIS-SRV02` | `192.168.56.31` |
| `BOREALIS-CTL` | `192.168.56.32` |

```bash
ip -4 addr
hostname -I
```

### 1.4 Mise à jour et vérification

```bash
sudo apt update && sudo apt upgrade -y
cat /etc/os-release      # Debian GNU/Linux 13 (trixie)
hostname                 # borealis-srv01
hostname -I              # 192.168.56.30
```

À l'issue de ce chapitre, BOREALIS-SRV01 est à jour, nommé et joignable sur le réseau du lab.

---

## Chapitre 2 · Utilisateurs, groupes et permissions

### 2.1 Groupes par fonction

| Groupe | Fonction |
|---|---|
| `borealis-admin` | Administration du serveur |
| `borealis-dev` | Ressources de développement |
| `borealis-web` | Ressources web |

```bash
sudo groupadd borealis-admin
sudo groupadd borealis-dev
sudo groupadd borealis-web
getent group borealis-admin borealis-dev borealis-web
```

### 2.2 Comptes

```bash
sudo usermod -aG borealis-admin alex          # compte d'administration nominatif
sudo useradd -m -s /bin/bash dev01
sudo useradd -m -s /bin/bash web01
sudo usermod -aG borealis-dev dev01
sudo usermod -aG borealis-web web01
```

### 2.3 Arborescence des données

```
/srv/borealis/
├── backup/   # sauvegardes, réservé à l'administration
├── dev/      # équipe développement
├── shared/   # ressources communes
└── web/      # ressources web
```

```bash
sudo mkdir -p /srv/borealis/{shared,dev,web,backup}
```

### 2.4 Droits

```bash
sudo chown root:borealis-dev   /srv/borealis/dev
sudo chown root:borealis-web   /srv/borealis/web
sudo chown root:borealis-admin /srv/borealis/backup
sudo chmod 2770 /srv/borealis/dev /srv/borealis/web /srv/borealis/backup
sudo chmod 2775 /srv/borealis/shared
ls -ld /srv/borealis/*
```

Le **bit SetGID** (le `2` de `2770`) fait hériter le groupe du dossier parent à tous les nouveaux fichiers : un fichier créé dans `dev/` appartient automatiquement à `borealis-dev`.

---

## Chapitre 3 · Validation du contrôle d'accès

Configurer des droits ne suffit pas : je vérifie qu'un utilisateur **peut** travailler dans son espace et **ne peut pas** toucher à celui des autres (principe du moindre privilège).

### 3.1 Profil développement

```bash
su - dev01
touch /srv/borealis/dev/test-dev.txt && ls -l /srv/borealis/dev/
# -rw-rw-r-- 1 dev01 borealis-dev ... test-dev.txt   → écriture OK, groupe hérité (SetGID)
touch /srv/borealis/web/interdit.txt
# Permission non accordée                               → isolation OK
```

<img width="590" height="106" alt="Refus d'écriture de dev01 dans web" src="https://github.com/user-attachments/assets/6e3b6136-6dfa-465c-a6b5-bda764f6c815" />

### 3.2 Protection des sauvegardes

```bash
touch /srv/borealis/backup/interdit.txt   # depuis dev01
# Permission non accordée
```

<img width="608" height="29" alt="Refus d'écriture de dev01 dans backup" src="https://github.com/user-attachments/assets/e32b8217-f023-45cd-acce-35e2d5fa10cc" />

Un compte présent sur le serveur n'a pas pour autant accès aux sauvegardes : cela limite le risque de suppression accidentelle.

### 3.3 Profil web

```bash
su - web01
touch /srv/borealis/web/test-web.txt    # OK
touch /srv/borealis/dev/interdit.txt    # Permission non accordée
```

<img width="578" height="75" alt="Refus d'écriture de web01 dans dev" src="https://github.com/user-attachments/assets/9aef415f-a030-40c2-a6d8-bc5ef021f17a" />

### 3.4 Bilan

| Profil | Développement | Web | Sauvegardes |
|---|:---:|:---:|:---:|
| `dev01` | ✅ Lecture/écriture | ❌ Refusé | ❌ Refusé |
| `web01` | ❌ Refusé | ✅ Lecture/écriture | ❌ Refusé |
| `borealis-admin` | selon privilèges | selon privilèges | ✅ Autorisé |

**Compétences** : utilisateurs et groupes, `chmod`, `chown`, SetGID, cloisonnement, tests positifs et négatifs.

---

## Chapitre 4 · Sécurisation de SSH et pare-feu

BOREALIS-SRV01 est administré depuis un poste Windows en SSH. SSH chiffre les échanges, mais une configuration par défaut reste trop permissive : je l'ai durcie par étapes, sans jamais couper mon accès.

### 4.1 Objectif

```
Poste admin Windows ──SSH (clé ED25519)──▶ BOREALIS-SRV01 (compte alex, puis sudo)
```

La clé privée reste sur le poste admin ; le serveur ne connaît que la clé publique.

| Mesure | Objectif |
|---|---|
| `PermitRootLogin no` | Pas de session distante directe en root |
| `MaxAuthTries 3` | 3 essais par connexion au lieu de 6 |
| Clé ED25519 | Authentification moderne sans mot de passe |
| `PasswordAuthentication no` | Plus de mot de passe SSH une fois la clé validée |
| UFW `deny incoming` | Seul SSH est ouvert |

### 4.2 Sauvegarde avant modification

```bash
sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.bak
```

### 4.3 Premier durcissement

```
PermitRootLogin no
MaxAuthTries 3
PubkeyAuthentication yes
```

```bash
sudo sshd -t                     # syntaxe : aucun message = valide
sudo systemctl reload ssh
sudo sshd -T | grep -E 'permitrootlogin|pubkeyauthentication|maxauthtries'
# maxauthtries 3
# permitrootlogin no
# pubkeyauthentication yes
```

`sshd -T` affiche la configuration **réellement appliquée**, pas seulement le contenu du fichier.

Preuve de configuration (`sshd_config`) :

<img width="198" height="113" alt="Paramètres de durcissement dans sshd_config" src="https://github.com/user-attachments/assets/6fd875af-a8f7-4655-9038-ac54591068df" />

Preuve de validation (`sshd -t`, rechargement, `sshd -T`) :

<img width="198" height="113" alt="Validation sshd -T" src="https://github.com/user-attachments/assets/38d20726-f5a8-4722-9110-d97d9692e270" />

### 4.4 Authentification par clé

Sur le poste Windows (PowerShell) :

```powershell
ssh-keygen -t ed25519 -C "alex@borealis"
```

| Fichier | Rôle | Emplacement |
|---|---|---|
| `id_ed25519` | Clé privée | Poste Windows uniquement |
| `id_ed25519.pub` | Clé publique | Serveur (`authorized_keys`) |

Sur le serveur :

```bash
mkdir -p ~/.ssh && chmod 700 ~/.ssh
nano ~/.ssh/authorized_keys      # coller la clé publique
chmod 600 ~/.ssh/authorized_keys
```

Test depuis le poste Windows : `ssh alex@192.168.56.30` → connexion sans mot de passe ✅

### 4.5 Désactivation du mot de passe

```
PubkeyAuthentication yes
PasswordAuthentication no
KbdInteractiveAuthentication no
PermitRootLogin no
```

```bash
sudo grep -RniE 'PasswordAuthentication|KbdInteractive|PermitRootLogin' /etc/ssh/sshd_config.d/   # pas de surcharge cachée
sudo sshd -t && sudo systemctl reload ssh
```

Je garde toujours une session ouverte pendant le test d'une nouvelle connexion : en cas d'erreur, je ne perds pas l'accès.

### 4.6 Pare-feu UFW

```bash
sudo apt install ufw -y
sudo ufw allow 22/tcp            # AVANT d'activer, pour ne pas se bloquer
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw enable
sudo ufw status verbose          # Status: active · deny (incoming)
```

### 4.7 Contrôle des ports à l'écoute

```bash
sudo ss -tulpen                  # services en écoute et processus associés
sudo ufw status numbered         # comparaison avec les règles
```

Un port en écoute n'est pas forcément exposé : tout dépend de l'interface et du pare-feu. L'objectif est de ne garder que le nécessaire.

> **Étape suivante** (chapitre 7) : restreindre SSH au seul réseau d'administration `192.168.56.0/24` et ajouter fail2ban, appliqués par Ansible.

---

## Chapitre 5 · Journaux et supervision

### 5.1 journald

```bash
sudo systemctl status systemd-journald    # active (running)
sudo journalctl -n 30 --no-pager
```

### 5.2 Journaux SSH

```bash
sudo journalctl -u ssh --since today --no-pager
sudo journalctl -u ssh --no-pager | grep "Accepted"                       # connexions réussies
sudo journalctl -u ssh --no-pager | grep -Ei "Failed|Invalid|refused"     # refus
```

Exemple : `Accepted publickey for alex from 192.168.56.1 port 54321 ssh2` → utilisateur, adresse du client, méthode d'authentification.

### 5.3 Suivi en temps réel

```bash
sudo journalctl -u ssh -f        # puis nouvelle connexion depuis le poste Windows
```

### 5.4 Conservation des journaux

`/etc/systemd/journald.conf.d/10-persistent.conf` :

```ini
[Journal]
Storage=persistent
SystemMaxUse=200M
```

```bash
sudo systemctl restart systemd-journald && sudo journalctl --flush
sudo ls -ld /var/log/journal
sudo journalctl --disk-usage
```

Les journaux survivent désormais aux redémarrages, avec un plafond de 200 Mo.

### 5.5 État du serveur

```bash
uptime      # charge
free -h     # mémoire
df -h       # disque
top         # processus
```

---

## Chapitre 6 · Automatisation Bash

### 6.1 Script de supervision

Le script [`scripts/monitoring.sh`](scripts/monitoring.sh) regroupe les contrôles du chapitre 5 en une seule commande : charge, RAM, disque, état de SSH et tentatives SSH refusées. Il affiche une **alerte** au-delà de 85 % de disque ou 90 % de RAM et renvoie un code retour exploitable (`0` = OK, `1` = alerte).

```bash
mkdir -p ~/scripts/logs
chmod +x ~/scripts/monitoring.sh
~/scripts/monitoring.sh
```

### 6.2 Historique

```bash
~/scripts/monitoring.sh >> ~/scripts/logs/monitoring.log 2>&1
```

`>>` ajoute chaque rapport à la suite, sans écraser les précédents.

### 6.3 Planification cron

```bash
crontab -e
```

```
0 */6 * * * /bin/bash /home/alex/scripts/monitoring.sh >> /home/alex/scripts/logs/monitoring.log 2>&1
```

Le rapport est généré automatiquement toutes les 6 heures.

### 6.4 Scripts complémentaires

| Script | Rôle |
|---|---|
| [`scripts/backup.sh`](scripts/backup.sh) | Archive `/srv/borealis` en conservant propriétaires et droits (SetGID compris), empreinte **SHA-256**, rotation des 7 dernières archives, option `--verifier` pour contrôler la dernière sauvegarde |
| [`scripts/audit-comptes.sh`](scripts/audit-comptes.sh) | Contrôle des comptes : UID 0 en double, comptes sans mot de passe, shells de connexion, dernières connexions, clés SSH autorisées, membres de `sudo` et `borealis-admin`, règles `NOPASSWD` |

Ces scripts sont déployés sur chaque serveur et planifiés par Ansible (playbook `06-scripts-cron.yml`) : supervision toutes les 6 h, sauvegarde chaque nuit à 2 h, audit des comptes chaque lundi, journaux avec rotation.

---

## Chapitre 7 · Ansible (en cours)

Objectif : administrer les serveurs depuis une machine dédiée, **BOREALIS-CTL** (`192.168.56.32`), avec des playbooks Ansible reproductibles plutôt que des commandes tapées à la main.

| Playbook | Rôle |
|---|---|
| [`00-ping.yml`](ansible/playbooks/00-ping.yml) | Vérifie la connexion SSH par clé et le sudo vers chaque serveur |
| [`01-baseline.yml`](ansible/playbooks/01-baseline.yml) | Mises à jour, paquets de base, fuseau horaire, et le **chapitre 2 en code** (groupes, comptes, dossiers SetGID) |
| [`02-ssh-ufw.yml`](ansible/playbooks/02-ssh-ufw.yml) | Durcissement SSH (fichier validé par `sshd -t` avant installation), SSH limité à `192.168.56.0/24`, refus par défaut, fail2ban |
| [`03-verification.yml`](ansible/playbooks/03-verification.yml) | Contrôles de conformité automatisés : échoue si une règle n'est pas appliquée |
| [`06-scripts-cron.yml`](ansible/playbooks/06-scripts-cron.yml) | Déploie supervision, sauvegarde et audit des comptes, avec leurs tâches planifiées et la rotation des journaux |

Les playbooks passent `ansible-playbook --syntax-check` et `ansible-lint` (profil *production*), contrôlés automatiquement à chaque modification du dépôt par GitHub Actions ([`.github/workflows/qualite.yml`](.github/workflows/qualite.yml)), comme les scripts avec ShellCheck. Les résultats sur le lab (exécution, test d'idempotence `changed=0`, test négatif) seront ajoutés ici avec leurs captures.

<!-- Captures du chapitre 7 à ajouter (fichiers dans docs/captures/) :
![Ansible ping](docs/captures/07-04-ping.png)
![Idempotence changed=0](docs/captures/07-05-idempotence.png)
![UFW](docs/captures/07-06-ufw.png)
![fail2ban](docs/captures/07-07-fail2ban.png)
![Conformité](docs/captures/07-08-verification.png)
-->

---

## Chapitre 8 · Docker

> [!IMPORTANT]
> Chapitre **pas encore réalisé** : BOREALIS-SRV02 n'est pas encore créé. Le playbook est prêt et vérifié.

Objectif : héberger un service sur **BOREALIS-SRV02** (`192.168.56.31`) dans un conteneur **durci**, déployé par Ansible ([`04-docker.yml`](ansible/playbooks/04-docker.yml)).

| Mesure | Pourquoi |
|---|---|
| Image `nginx-unprivileged` | Le serveur web ne tourne pas en root dans le conteneur |
| `read_only: true` + `tmpfs /tmp` | Le conteneur ne peut pas modifier son propre système de fichiers |
| `cap_drop: ALL` | Aucune capacité Linux privilégiée |
| `no-new-privileges` | Impossible d'élever ses droits, même via un binaire setuid |
| Volume du site en lecture seule | Le contenu est géré par le groupe `borealis-web`, pas par le conteneur |
| Mémoire limitée à 128 Mo | Un incident ne sature pas le serveur |
| Port publié sur `192.168.56.31:8080` uniquement | Docker peut contourner UFW : on n'expose pas sur toutes les interfaces |
| Journaux Docker plafonnés (3 × 10 Mo) | Le disque ne se remplit pas |
| Healthcheck | L'état du service est vérifiable (`healthy`) |

Résultats et captures : à venir.

---

## Chapitre 9 · Validation

Deux niveaux de contrôle, lancés depuis BOREALIS-CTL :

- [`tests/run-tests.sh`](tests/run-tests.sh) : tests **fonctionnels et négatifs** vus de l'extérieur. Connexion par clé acceptée ; mot de passe et root refusés ; seuls les ports attendus ouverts ; UFW et fail2ban actifs ; conteneur non root, en lecture seule, sans capacités et `healthy`. Le code retour est le nombre d'échecs.
- [`05-audit-lynis.yml`](ansible/playbooks/05-audit-lynis.yml) : audit **Lynis** de chaque serveur, indice de durcissement affiché et rapport rapatrié dans `docs/audits/`.

Résultats et captures : à venir.

---

## Chapitre 10 · Procédures et bilan

Fiches d'exploitation rédigées à partir du lab, dans [`docs/procedures/`](docs/procedures/) :

| Fiche | Usage |
|---|---|
| [Ajouter un utilisateur](docs/procedures/01-ajouter-utilisateur.md) | Arrivée et départ, moindre privilège |
| [Perte d'accès SSH](docs/procedures/02-perte-acces-ssh.md) | Diagnostic selon le message d'erreur |
| [Mises à jour](docs/procedures/03-mises-a-jour.md) | Patch mensuel avec contrôle |
| [Ajouter un serveur](docs/procedures/04-ajouter-serveur.md) | Nouvelle VM conforme en quelques minutes |
| [Service conteneurisé](docs/procedures/05-service-docker.md) | Exploitation du conteneur web |
| [Restaurer une sauvegarde](docs/procedures/06-restaurer-sauvegarde.md) | Restauration d'un fichier ou de tout `/srv/borealis` |

Le [bilan du lab](docs/BILAN.md) sera complété avec les résultats mesurés du chapitre 9.

---

## Contenu du dépôt

```
Borealis-Linux-Lab/
├── README.md
├── .github/workflows/qualite.yml     # contrôle qualité automatique (ShellCheck, ansible-lint)
├── scripts/
│   ├── monitoring.sh                 # supervision (chapitre 6)
│   ├── backup.sh                     # sauvegarde vérifiée par SHA-256, rotation
│   └── audit-comptes.sh              # audit des comptes et des accès
├── ansible/                          # chapitres 7 à 9
│   ├── ansible.cfg
│   ├── inventory.ini
│   ├── group_vars/                   # comptes, groupes, dossiers, réseau, Docker
│   └── playbooks/
│       ├── 00-ping.yml               # connectivité
│       ├── 01-baseline.yml           # socle + chapitre 2 en code
│       ├── 02-ssh-ufw.yml            # SSH durci, UFW, fail2ban
│       ├── 03-verification.yml       # conformité automatisée
│       ├── 04-docker.yml             # Docker et conteneur web durci
│       ├── 05-audit-lynis.yml        # audit de sécurité
│       ├── 06-scripts-cron.yml       # scripts d'exploitation planifiés
│       └── templates/                # sshd, fail2ban, Docker, page web
├── tests/run-tests.sh                # chapitre 9 : tests fonctionnels et négatifs
└── docs/
    ├── architecture.md               # schéma, adressage, flux, couches de sécurité
    ├── procedures/                   # chapitre 10 : 6 fiches d'exploitation
    ├── BILAN.md                      # bilan du lab
    ├── audits/                       # rapports Lynis
    └── captures/                     # captures d'écran
```

Aucune clé privée, aucun mot de passe et aucune adresse publique ne sont publiés dans ce dépôt.
