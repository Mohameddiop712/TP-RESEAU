# TP SSH : Mise en place du protocole SSH

> **Cours :** Services Réseaux Avancés (Dr GUEYE), L3 GLSI, DGI-ESP / UCAD, 2026-2027  
> **Réalisé par :** Mohamadou Ndiouma DIOP  
> **Rapport complet :** [TP_SSH_Rapport_DIOP.pdf](TP_SSH_Rapport_DIOP.pdf)

## Objectif

Utiliser SSH pour sécuriser l'accès à une machine distante : installation du serveur, connexion depuis un client, authentification par clés, puis tunnels SSH vers un serveur web et une base de données.

## Environnement

| Rôle | Machine | Système et adresse |
|---|---|---|
| Serveur SSH | VM VirtualBox « Ubuntu » | Ubuntu 26.10, OpenSSH, carte Host-Only `192.168.56.101`, compte `mohamed` |
| Client Windows | PC hôte Windows 11 Pro | Client OpenSSH (PowerShell), Edge, `192.168.56.1` |
| Client Linux | Ubuntu 24.04 (WSL 2) | Machine `srv-vnc`, compte `diop`, client SSH et client MariaDB |

## 1. Installation du serveur SSH

```bash
sudo apt update && sudo apt install openssh-server
sudo systemctl enable ssh && sudo systemctl start ssh
sudo systemctl status ssh --no-pager
ss -tln sport = :22
```

Le service est `enabled` et `active (running)`, `sshd` écoute sur `0.0.0.0:22` et `[::]:22`.

![Figure 1 : Service ssh actif et port 22 en écoute sur le serveur](captures/01-service-ssh-actif-et-port-22-en-ecoute-sur-le.png)
*Figure 1 : Service ssh actif et port 22 en écoute sur le serveur*

## 2. Connexion depuis le client Windows

```powershell
ssh-keygen -R 192.168.56.101      # retirer l'ancienne empreinte
ssh mohamed@192.168.56.101
```

À la première connexion, le client affiche l'empreinte ED25519 du serveur. Une fois acceptée, elle est enregistrée dans `known_hosts`, ce qui protège ensuite contre une attaque de l'homme du milieu.

![Figure 2 : Première connexion depuis Windows : empreinte ED25519, session ouverte et IP du serveur](captures/02-premiere-connexion-depuis-windows-empreinte.png)
*Figure 2 : Première connexion depuis Windows : empreinte ED25519, session ouverte et IP du serveur*

## 3. Authentification par clés

### 3.1 Génération d'une paire de clés

```bash
ssh-keygen -t rsa -f ~/.ssh/id_rsa_mhd
```

Deux fichiers sont créés : `id_rsa_mhd`, la clé privée qui ne quitte jamais la machine, et `id_rsa_mhd.pub`, la clé publique.

![Figure 3 : Génération d’une paire de clés RSA 3072 bits et contenu de ~/.ssh](captures/03-generation-dune-paire-de-cles-rsa-3072-bits-et.png)
*Figure 3 : Génération d’une paire de clés RSA 3072 bits et contenu de ~/.ssh*

### 3.2 Connexion sans mot de passe depuis le client Linux

C'est la clé publique **du client** qui doit se trouver dans `~/.ssh/authorized_keys` du compte visé sur le serveur.

```bash
ssh-copy-id mohamed@192.168.56.101
ssh mohamed@192.168.56.101 hostname   # renvoie mohamed-VirtualBox sans mot de passe
```

![Figure 4 : Clé du client déjà installée par ssh-copy-id et connexion sans mot de passe](captures/04-cle-du-client-deja-installee-par-ssh-copy-id-et.png)
*Figure 4 : Clé du client déjà installée par ssh-copy-id et connexion sans mot de passe*

## 4. Tunnels SSH

Un tunnel local (`-L port_local:hôte:port_distant`) fait passer un autre protocole dans la connexion SSH chiffrée.

### 4.1 Vers le serveur web (Apache)

```powershell
ssh -L 1024:127.0.0.1:80 mohamed@192.168.56.101
```

`http://localhost:1024` affiche la page Apache du serveur à travers le tunnel.

![Figure 5 : Tunnel 1024 → 80 depuis Windows et page Apache affichée sur http://localhost:1024](captures/05-tunnel-1024-80-depuis-windows-et-page-apache.png)
*Figure 5 : Tunnel 1024 → 80 depuis Windows et page Apache affichée sur http://localhost:1024*

### 4.2 Vers la base de données (MariaDB)

```bash
ssh -f -N -L 3307:127.0.0.1:3306 mohamed@192.168.56.101
```

Le client MariaDB se connecte alors à `127.0.0.1:3307` et interroge la table `etudiants` de la base `tp_ssh` sans que MariaDB soit exposé sur le réseau.

![Figure 6 : Tunnel 3307 → 3306 depuis le client Linux et requêtes sur la base tp_ssh](captures/06-tunnel-3307-3306-depuis-le-client-linux-et.png)
*Figure 6 : Tunnel 3307 → 3306 depuis le client Linux et requêtes sur la base tp_ssh*

## Conclusion

OpenSSH a été installé, vérifié et utilisé depuis un client Windows (contrôle de l'empreinte du serveur) et depuis un client Linux. L'authentification par clés permet la connexion sans mot de passe. Les tunnels montrent que SSH ne sert pas qu'à ouvrir un terminal : il sécurise aussi d'autres protocoles.
