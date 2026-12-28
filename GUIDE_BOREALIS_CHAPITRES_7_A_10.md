# Guide complet Borealis · Chapitres 7 à 10

> Document pour toi uniquement, à ne pas mettre sur GitHub. Suis les chapitres dans l'ordre : 7, puis 8, 9 et 10.

## Sommaire
- Partie 1 · Chapitre 7 · Ansible depuis BOREALIS-CTL
- Partie 2 · Chapitre 8 · Docker sur BOREALIS-SRV02
- Partie 3 · Chapitre 9 · Validation
- Partie 4 · Chapitre 10 · Procédures et bilan
- Partie 5 · Mettre les fichiers sur GitHub

---

# Partie 1 · Chapitre 7 · Ansible depuis BOREALIS-CTL


### Étape 0 · Avant de commencer (sur SRV01)

1. Vérifie que tu te connectes toujours en clé depuis Windows : `ssh alex@192.168.56.30`
2. Vérifie que `alex` peut utiliser sudo : `sudo -v`
3. Fais un **instantané (snapshot) VirtualBox** de BOREALIS-SRV01, nommé `avant-ansible`.
   Si un playbook casse quelque chose, tu reviens en arrière en 1 clic.

---

### Étape 1 · Créer BOREALIS-CTL

1. Dans VirtualBox : clic droit sur BOREALIS-SRV01 → **Cloner** → nom `BOREALIS-CTL`,
   politique d'adresse MAC : **Générer de nouvelles adresses MAC**, clone **intégral**.
2. Démarre BOREALIS-CTL et connecte-toi dans la console VirtualBox.
3. Renomme la machine :
   ```bash
   sudo hostnamectl set-hostname borealis-ctl
   sudo sed -i 's/borealis-srv01/borealis-ctl/g' /etc/hosts
   ```
4. Change l'adresse IP en `192.168.56.32`. Regarde d'abord comment l'IP est configurée :
   ```bash
   cat /etc/network/interfaces
   ```
   Remplace `192.168.56.30` par `192.168.56.32` dans ce fichier, puis :
   ```bash
   sudo systemctl restart networking
   hostname -I        # doit afficher 192.168.56.32
   ```
5. Un clone garde les mêmes clés d'hôte SSH que l'original : on les régénère.
   ```bash
   sudo rm /etc/ssh/ssh_host_*
   sudo dpkg-reconfigure openssh-server
   sudo systemctl restart ssh
   ```
6. Depuis Windows, teste : `ssh alex@192.168.56.32`
   (Windows va signaler une nouvelle empreinte : c'est normal, réponds `yes`.)

📸 Capture 1 : `hostnamectl` et `hostname -I` sur borealis-ctl.

---

### Étape 2 · Clé SSH dédiée à Ansible (sur CTL)

CTL doit pouvoir se connecter à SRV01 sans mot de passe. On lui crée sa propre clé.

```bash
ssh-keygen -t ed25519 -C "ansible@borealis-ctl"      # Entrée, Entrée (pas de phrase de passe pour le lab)
cat ~/.ssh/id_ed25519.pub                             # copie cette ligne
```

Le mot de passe SSH est désactivé sur SRV01, donc `ssh-copy-id` ne marchera pas. Depuis ta session Windows **connectée à SRV01** :

```bash
nano ~/.ssh/authorized_keys     # colle la clé de CTL sur une NOUVELLE ligne, enregistre
```

Retour sur CTL :

```bash
ssh alex@192.168.56.30 hostname     # doit répondre borealis-srv01 sans mot de passe
```

📸 Capture 2 : la commande ci-dessus qui répond `borealis-srv01`.

---

### Étape 3 · Installer Ansible (sur CTL)

```bash
sudo apt update
sudo apt install -y ansible git
ansible --version
```

Le paquet Debian `ansible` contient déjà les collections utilisées (`community.general` pour UFW et le fuseau horaire).

📸 Capture 3 : `ansible --version`.

---

### Étape 4 · Récupérer les fichiers du dépôt (sur CTL)

Une fois les fichiers `ansible/` et `scripts/` poussés sur GitHub (voir la fin du guide) :

```bash
cd ~
git clone https://github.com/kieferalexandre1-creator/Borealis-Linux-Lab.git
cd Borealis-Linux-Lab/ansible
```

---

### Étape 5 · sudo sans mot de passe pour alex (sur SRV01)

Sinon Ansible devra te demander le mot de passe sudo à chaque lancement (`-K`). Les deux marchent ; pour un lab, le plus simple :

```bash
echo 'alex ALL=(ALL) NOPASSWD:ALL' | sudo tee /etc/sudoers.d/90-alex
sudo chmod 440 /etc/sudoers.d/90-alex
sudo visudo -c        # doit répondre "parsed OK"
```

> Si tu préfères garder le mot de passe sudo, ajoute `-K` à toutes les commandes `ansible-playbook` ci-dessous.

---

### Étape 6 · Premier test : ping

```bash
ansible-playbook playbooks/00-ping.yml
```

Résultat attendu : `ok=3` pour borealis-srv01, et le message `Debian 13 (192.168.56.30)`.

📸 Capture 4 : le récapitulatif `PLAY RECAP`.

---

### Étape 7 · Socle de base (chapitre 2 en code)

D'abord **à blanc** (Ansible montre ce qu'il ferait sans rien changer) :

```bash
ansible-playbook playbooks/01-baseline.yml --check --diff
```

Puis pour de vrai :

```bash
ansible-playbook playbooks/01-baseline.yml
```

Les groupes, comptes et dossiers existent déjà depuis le chapitre 2 : la plupart des tâches doivent être `ok` (vert) et pas `changed` (jaune). C'est la preuve que ton chapitre 2 et le playbook décrivent le même état.

**Test d'idempotence** : relance exactement la même commande. Le récapitulatif doit afficher **`changed=0`**.

📸 Capture 5 : le `PLAY RECAP` du 2ᵉ lancement avec `changed=0`. **C'est la capture la plus importante pour un recruteur.**

---

### Étape 8 · Durcissement SSH, UFW et fail2ban

⚠️ **Garde ta session Windows ouverte sur SRV01 pendant cette étape.**

```bash
ansible-playbook playbooks/02-ssh-ufw.yml --check --diff
ansible-playbook playbooks/02-ssh-ufw.yml
```

Ce playbook :
- installe un fichier `/etc/ssh/sshd_config.d/10-borealis-hardening.conf`, **vérifié par `sshd -t` avant d'être posé** ;
- n'autorise SSH que depuis `192.168.56.0/24`, **avant** de passer en refus par défaut ;
- active fail2ban (bannissement 1 h après 5 échecs en 10 min).

Ensuite, depuis Windows, ouvre une **nouvelle** connexion : `ssh alex@192.168.56.30` → elle doit marcher.

Sur SRV01 :

```bash
sudo ufw status verbose
sudo fail2ban-client status sshd
```

📸 Capture 6 : `ufw status verbose` (règle `22/tcp ALLOW IN 192.168.56.0/24`).
📸 Capture 7 : `fail2ban-client status sshd`.

> **Point d'attention** : le fichier contient `AllowGroups borealis-admin`. Seuls les membres de ce groupe peuvent se connecter en SSH (alex l'est). dev01 et web01 ne peuvent plus ouvrir de session SSH : c'est voulu.

---

### Étape 9 · Contrôles de conformité automatisés

```bash
ansible-playbook playbooks/03-verification.yml
```

Chaque contrôle doit être vert avec son message : « SSH durci… », « UFW actif… », et une ligne par dossier `/srv/borealis/...` avec son groupe et `02770`.

📸 Capture 8 : les messages verts et le `PLAY RECAP` sans `failed`.

**Test négatif** (pour prouver que le contrôle sert à quelque chose) : sur SRV01, `sudo chmod 0777 /srv/borealis/backup`, relance le playbook 03 → il doit **échouer** sur ce dossier. Puis répare avec le playbook 01 et relance le 03 → tout redevient vert.

📸 Capture 9 : l'échec sur `/srv/borealis/backup`.
📸 Capture 10 : le retour au vert après correction.

---

### Si ça bloque

| Symptôme | Cause probable | Solution |
|---|---|---|
| `UNREACHABLE` | clé de CTL absente sur SRV01 | refaire l'étape 2 |
| `Missing sudo password` | sudo demande un mot de passe | étape 5, ou ajouter `-K` |
| `couldn't resolve module community.general.ufw` | collection absente | `sudo apt install ansible` (pas `ansible-core`) |
| Plus d'accès SSH à SRV01 | erreur de règle | console VirtualBox → `sudo ufw disable`, ou restaurer l'instantané `avant-ansible` |
| `Host key verification failed` | 1re connexion de CTL vers SRV01 | `ssh alex@192.168.56.30` une fois et répondre `yes` |

---

# Partie 2 · Chapitre 8 · Docker sur BOREALIS-SRV02 (≈ 1 h 30)

### 1. Créer SRV02
1. Instantané de SRV01, puis **clone intégral** de SRV01 en `BOREALIS-SRV02` (nouvelles adresses MAC).
   Prévois **2 Go de RAM** pour SRV02.
2. Console de SRV02 :
   ```bash
   sudo hostnamectl set-hostname borealis-srv02
   sudo sed -i 's/borealis-srv01/borealis-srv02/g' /etc/hosts
   sudo sed -i 's/192.168.56.30/192.168.56.31/' /etc/network/interfaces
   sudo rm /etc/ssh/ssh_host_* && sudo dpkg-reconfigure openssh-server
   sudo systemctl restart networking ssh
   hostname -I         # 192.168.56.31
   ```
   La clé de CTL est déjà dans `authorized_keys` (clonée depuis SRV01) : rien à refaire.

### 2. Déclarer SRV02 dans Ansible (sur CTL)
Dans `ansible/inventory.ini`, décommente les **deux** lignes `borealis-srv02`, puis :
```bash
ssh alex@192.168.56.31 hostname                  # répondre yes la première fois
ansible-playbook playbooks/00-ping.yml
ansible-playbook playbooks/01-baseline.yml --limit borealis-srv02
ansible-playbook playbooks/02-ssh-ufw.yml  --limit borealis-srv02
```

### 3. Déployer Docker et le service web
```bash
ansible-playbook playbooks/04-docker.yml --check     # peut signaler des erreurs à blanc avant que Docker soit installé : normal
ansible-playbook playbooks/04-docker.yml
```
Sur SRV02 :
```bash
sudo docker ps                                     # STATUS : Up … (healthy)  — attendre 30 s
sudo docker inspect borealis-web --format 'user={{.Config.User}} ro={{.HostConfig.ReadonlyRootfs}} caps={{.HostConfig.CapDrop}}'
```
Depuis Windows, navigateur : `http://192.168.56.31:8080` → page « Borealis Linux Lab ».

📸 `08-01-docker-ps.png` · `08-02-page-web.png` · `08-03-inspect.png`

**Test d'idempotence** : relance `04-docker.yml` → `changed=0`.

---

# Partie 3 · Chapitre 9 · Validation (≈ 45 min)

### 1. Tests depuis CTL
```bash
cd ~/Borealis-Linux-Lab
chmod +x tests/run-tests.sh
./tests/run-tests.sh
```
Résultat attendu : toutes les lignes `[OK]` et `Résultat : xx test(s), 0 échec(s)`.
Si une ligne est en `[ÉCHEC]` : **ne la cache pas**, note-la et envoie-la-moi. Un échec trouvé puis corrigé, c'est exactement ce qu'un recruteur veut voir.

📸 `09-01-tests.png`

### 2. Audit Lynis
```bash
cd ansible
ansible-playbook playbooks/05-audit-lynis.yml
```
Note les deux indices affichés (ex. `borealis-srv01 : 72/100`). Les rapports sont copiés dans `docs/audits/`.

📸 `09-02-lynis.png`

Bonus : dans le rapport, les lignes `suggestion[]=` donnent les pistes d'amélioration. Choisis-en 2 ou 3, corrige-les, relance l'audit : la hausse de l'indice est une très bonne preuve pour le bilan.

---

# Partie 4 · Chapitre 10 · Procédures et bilan (≈ 30 min)

Les fiches de `docs/procedures/` sont déjà écrites. Teste-en au moins une pour de vrai, par exemple **04 · Ajouter un serveur**, ou la **02** en coupant volontairement SSH sur un clone.

Ensuite, envoie-moi :
- tes captures des chapitres 7, 8 et 9 ;
- le résultat des tests et les indices Lynis ;
- les problèmes rencontrés et ce que tu as fait.

Je rédige alors les sections « Résultats » des chapitres 7 à 9 et le `docs/BILAN.md` avec **tes vrais chiffres**, et on passe le badge du README à « Terminé ».

---

# Partie 5 · Mettre les fichiers sur GitHub

À faire **avant** l'étape 4 du chapitre 7, car CTL récupère les playbooks depuis GitHub.

1. Extrais `1_GitHub_Borealis.zip`.
2. Sur la page du dépôt Borealis-Linux-Lab : **Add file → Upload files**.
3. Glisse **tout le contenu** du dossier extrait : `README.md`, `.gitignore`, `scripts/`, `ansible/`, `tests/`, `docs/`. GitHub garde l'arborescence.
   `.gitignore` commence par un point : si Windows le cache, crée-le sur GitHub avec **Add file → Create new file** et copie son contenu.
4. Message de commit : `Borealis : README complet, playbooks Ansible, Docker, tests et procédures`.
5. **Ne mets jamais** sur GitHub : `id_ed25519` (clé privée), un mot de passe, ce guide.
6. Au fil des chapitres, dépose tes captures dans `docs/captures/` avec les noms indiqués dans `docs/captures/README.md`.
