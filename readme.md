# Infrastructure d'automatisation Ansible

Projet Ansible multi-OS pour l'automatisation de serveurs Linux (Ubuntu/Debian, Fedora) et Windows Server, avec gestion des secrets, rôles réutilisables et compatibilité cross-plateforme.

## Objectif

Ce projet part de zéro pour construire une infrastructure d'automatisation réaliste, couvrant les patterns courants du monde professionnel : structure en rôles, secrets chiffrés, inventaire multi-OS, et déploiement reproductible.

## Environnement

- **Nœud de contrôle** : VM Debian 12 (VMware)
- **Cibles** :
  - VM Debian 12 (Linux, réutilisée comme cible — `ansible_os_family == "Debian"` couvre aussi Ubuntu)
  - VM Fedora Server (Linux)
  - VM Windows Server (évaluation, via WinRM)
- **Réseau** : NAT (VMware)

## Structure du projet

```
.
├── ansible.cfg
├── requirements.yml        # Collections externes (galaxy ou GitHub)
├── inventory/
│   └── hosts.yml           # IPs des VMs VMware
├── group_vars/
│   └── ...                 # Variables par groupe, secrets chiffrés (Vault)
├── roles/
│   ├── linux_common/       # Base commune Linux (paquets, utilisateurs, durcissement)
│   ├── webserver/          # Déploiement serveur web
│   ├── database/           # Déploiement MariaDB
│   └── windows_iis/        # Déploiement IIS sur Windows Server
├── site.yml                # Playbook principal
└── README.md
```

## Rôles

| Rôle | Description |
|---|---|
| `linux_common` | Configuration de base commune à toutes les cibles Linux |
| `webserver` | Installation et configuration d'un serveur web |
| `database` | Déploiement et sécurisation de MariaDB |
| `windows_iis` | Déploiement d'IIS sur Windows Server via WinRM |

## Gestion des secrets

Les secrets (mots de passe, clés) sont chiffrés avec **Ansible Vault** (AES256), pas de valeurs en clair dans le dépôt. Les tâches sensibles utilisent `no_log: true` pour éviter toute fuite dans les logs.

```bash
# Éditer les secrets
ansible-vault edit group_vars/all/vault.yml

# Lancer un playbook avec le vault
ansible-playbook site.yml --ask-vault-pass
```

## Prérequis

Sur la machine de contrôle (Debian 12) :

```bash
sudo apt install ansible-core
pip install pywinrm --break-system-packages   # requis pour les cibles Windows
ansible-galaxy install -r requirements.yml
```

> Si Ansible Galaxy est bloqué par le réseau, les collections peuvent être récupérées directement depuis les tags GitHub des dépôts correspondants.

## Préparer les cibles

**Linux** : distribuer les clés SSH vers les hôtes cibles.

```bash
ssh-copy-id user@<ip-cible>
```

**Windows** : activer WinRM sur la VM Windows Server via le script `ConfigureRemotingForAnsible.ps1` (PowerShell, à exécuter en administrateur sur la cible).

## Utilisation

1. Renseigner les IPs réelles des VMs VMware dans `inventory/hosts.yml`.
2. Vérifier la syntaxe :
   ```bash
   ansible-playbook site.yml --syntax-check
   ```
3. Exécuter en mode simulation :
   ```bash
   ansible-playbook site.yml --check --ask-vault-pass
   ```
4. Exécuter réellement :
   ```bash
   ansible-playbook site.yml --ask-vault-pass
   ```

## Idempotence

Le playbook est idempotent : une seconde exécution ne doit rien changer (`changed=0`).

> **Piège rencontré** : après le changement du mot de passe root MariaDB au premier run, les runs suivants échouaient faute d'utiliser les nouveaux identifiants pour se reconnecter. Correction : fournir `login_user` / `login_password` mis à jour dans les tâches concernées. Validé par un second run : `ok=18, changed=0, failed=0`.

## Points clés retenus

- **Continuité des identifiants** : après un changement de mot de passe, les tâches suivantes doivent utiliser les nouveaux identifiants pour se reconnecter.
- **Debian comme substitut d'Ubuntu** : `ansible_os_family == "Debian"` étant partagé, une VM Debian existante peut servir de cible pour la logique "Ubuntu" sans modifier l'inventaire.
- **Vault réel, pas de placeholders** : le chiffrement AES256 effectif est indispensable pour une gestion des secrets crédible.
- **Repli GitHub pour les collections** : utile quand Ansible Galaxy est inaccessible sur le réseau.

## Prochaines étapes

- [ ] Renseigner les IPs VMware réelles dans l'inventaire
- [ ] Configurer WinRM sur la VM Windows Server
- [ ] Distribuer les clés SSH sur les cibles Linux
- [ ] Exécuter la séquence syntax-check → check mode → exécution réelle