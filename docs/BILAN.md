# Bilan du laboratoire Borealis

> À compléter à la fin du chapitre 9, uniquement avec des résultats réellement obtenus.

## Ce qui a été construit
- 3 serveurs Debian 13 : SRV01 (administration, durcissement), SRV02 (Docker), CTL (Ansible)
- Comptes et droits cloisonnés, SSH par clé uniquement, pare-feu en refus par défaut, fail2ban
- Supervision par script Bash planifié, journaux persistants
- Configuration entièrement reproductible avec 6 playbooks Ansible
- Un service web conteneurisé non root, en lecture seule

## Résultats mesurés
| Contrôle | Résultat |
|---|---|
| Tests `tests/run-tests.sh` | ⟨xx tests, 0 échec⟩ |
| Idempotence playbook 01 | ⟨changed=0⟩ |
| Indice Lynis SRV01 | ⟨xx/100⟩ |
| Indice Lynis SRV02 | ⟨xx/100⟩ |

## Difficultés rencontrées et solutions
- ⟨problème réel⟩ → ⟨solution⟩

## Ce que j'ai appris
- ⟨à rédiger⟩

## Pistes d'amélioration
- Centraliser les journaux des 3 serveurs (rsyslog ou Loki)
- Supervision avec alertes (Zabbix ou Uptime Kuma)
- Sauvegarde automatisée de `/srv/borealis` vers un 4ᵉ serveur
- Chiffrer les secrets Ansible avec `ansible-vault`
