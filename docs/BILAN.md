# Bilan du laboratoire Borealis

![Avancement](https://img.shields.io/badge/Avancement-6%20%2F%2010%20chapitres-22d3ee)

> **Bilan intermédiaire · chapitres 1 à 6** (serveur BOREALIS-SRV01).
> Les chapitres 7 à 10 (Ansible, Docker, validation, procédures) sont prêts dans le dépôt ; leurs résultats mesurés seront ajoutés ici après exécution sur le lab.

---

## 1. Ce qui est en place

| Domaine | Réalisé sur BOREALIS-SRV01 |
|---|---|
| Système | Debian 13 (Trixie), nom `borealis-srv01`, adresse fixe `192.168.56.30`, système à jour |
| Comptes et droits | 3 groupes métier (`borealis-admin`, `borealis-dev`, `borealis-web`), comptes `dev01` et `web01`, arborescence `/srv/borealis` avec SetGID |
| Accès distant | SSH par clé ED25519 uniquement, root interdit, 3 tentatives maximum, mot de passe désactivé |
| Pare-feu | UFW actif, entrées refusées par défaut, SSH seul autorisé |
| Journaux | journald en stockage persistant, plafonné à 200 Mo, suivi des connexions SSH |
| Supervision | Script `monitoring.sh` (charge, RAM, disque, SSH) lancé par cron toutes les 6 heures |

---

## 2. Résultats vérifiés

### Contrôle d'accès (chapitre 3)

Tests positifs **et** négatifs réalisés avec les comptes `dev01` et `web01` :

| Profil | Développement | Web | Sauvegardes |
|---|:---:|:---:|:---:|
| `dev01` | ✅ écriture autorisée | ❌ refusé | ❌ refusé |
| `web01` | ❌ refusé | ✅ écriture autorisée | ❌ refusé |

Le fichier créé par `dev01` dans `dev/` appartient bien au groupe `borealis-dev` : l'héritage SetGID fonctionne.

### Configuration SSH appliquée (chapitre 4)

Vérifiée avec `sshd -T`, qui affiche la configuration réellement chargée par le service :

```
permitrootlogin no
maxauthtries 3
pubkeyauthentication yes
```

Connexion depuis le poste Windows par clé, sans mot de passe : ✅

---

## 3. Méthode retenue

- **Sauvegarder avant de modifier** : copie de `sshd_config` avant chaque changement.
- **Valider avant d'appliquer** : `sshd -t` avant tout rechargement de SSH.
- **Garder une session ouverte** pendant un changement de SSH ou de pare-feu, pour ne jamais perdre l'accès.
- **Tester dans les deux sens** : vérifier qu'un accès autorisé fonctionne **et** qu'un accès interdit est bien refusé.
- **Documenter chaque étape** pour qu'elle soit reproductible.

---

## 4. Ce que j'ai appris

- Le modèle de droits Linux (propriétaire, groupe, SetGID) permet un vrai cloisonnement par équipe, à condition d'être testé.
- Le fichier de configuration et la configuration réellement appliquée peuvent différer : `sshd -T` fait foi.
- Un pare-feu se pense dans l'ordre : on autorise SSH **avant** de passer en refus par défaut.
- Des journaux non persistants disparaissent au redémarrage, et avec eux la trace d'un incident.

---

## 5. Prochaines étapes

| Chapitre | Objectif | État |
|---|---|---|
| 7 · Ansible | Configuration reproductible depuis BOREALIS-CTL | Code prêt · exécution à venir |
| 8 · Docker | Service web conteneurisé et durci sur BOREALIS-SRV02 | Code prêt · exécution à venir |
| 9 · Validation | Tests automatisés et audit Lynis | Scripts prêts · résultats à venir |
| 10 · Documentation | Procédures d'exploitation et bilan final | Procédures rédigées |

Résultats à ajouter après le chapitre 9 : nombre de tests réussis, idempotence des playbooks (`changed=0`), indices de durcissement Lynis de chaque serveur, difficultés rencontrées et solutions.

---

## 6. Pistes d'amélioration

- Centraliser les journaux des 3 serveurs (rsyslog ou Loki)
- Supervision avec alertes (Zabbix ou Uptime Kuma)
- Copier les sauvegardes vers un 4ᵉ serveur (règle 3-2-1)
- Chiffrer les secrets Ansible avec `ansible-vault`
