# TP VNC : Configuration et utilisation de VNC et noVNC

> **Cours :** Services Réseaux Avancés (Dr GUEYE), L3 GLSI, DGI-ESP / UCAD, 2026-2027  
> **Réalisé par :** Mohamadou Ndiouma DIOP, le 2 décembre 2026  
> **Rapport complet :** [TP_VNC_noVNC_Rapport_DIOP.pdf](TP_VNC_noVNC_Rapport_DIOP.pdf)

## Objectif

Prendre le contrôle d'un bureau Linux à distance avec TigerVNC, sécuriser la connexion par un tunnel SSH, puis y accéder depuis un simple navigateur grâce à noVNC et websockify, avec démarrage automatique par systemd.

## Environnement

| Élément | Configuration |
|---|---|
| Serveur | Ubuntu 24.04.5 LTS sous WSL 2 (systemd actif), machine `srv-vnc`, `172.22.100.238`, utilisateur `diop` |
| Logiciels serveur | TigerVNC 1.13.1, XFCE 4.18, OpenSSH 9.6, noVNC (dépôt GitHub), websockify 0.10.0 |
| Client | Windows 11 : TigerVNC Viewer 1.16.2, client OpenSSH, Microsoft Edge |

Aucun mot de passe (compte ou VNC) n'apparaît dans les captures.

## Partie A : serveur VNC, client et tunnel SSH

### A.1 Installation et configuration du serveur

```bash
sudo apt-get update && sudo apt-get upgrade -y
sudo apt-get install -y tigervnc-standalone-server tigervnc-common xfce4 xfce4-goodies dbus-x11
vncpasswd
```

![Figure 1 : Mise à jour et installation de TigerVNC, XFCE et dbus-x11](captures/01-mise-a-jour-et-installation-de-tigervnc-xfce-et.png)
*Figure 1 : Mise à jour et installation de TigerVNC, XFCE et dbus-x11*

Le fichier `~/.vnc/xstartup` lance XFCE. Sous WSL, il a fallu ajouter `wait` et forcer X11.

![Figure 2 : Arrêt du serveur, fichier ~/.vnc/xstartup et chmod +x](captures/02-arret-du-serveur-fichier-vnc-xstartup-et-chmod-x.png)
*Figure 2 : Arrêt du serveur, fichier ~/.vnc/xstartup et chmod +x*

TigerVNC n'écoute par défaut que sur `127.0.0.1`. Avec `vncserver :1 -localhost no`, il écoute sur `0.0.0.0:5901`.

![Figure 3 : Relance du serveur : localhost seul, puis -localhost no](captures/03-relance-du-serveur-localhost-seul-puis-localhost.png)
*Figure 3 : Relance du serveur : localhost seul, puis -localhost no*

### A.2 Connexion depuis le client

![Figure 4 : TigerVNC Viewer connecté à 172.22.100.238:1](captures/04-tigervnc-viewer-connecte-a-172-22-100-238-1.png)
*Figure 4 : TigerVNC Viewer connecté à 172.22.100.238:1*

### A.3 Sécurisation par tunnel SSH

Sous Windows, le port local 5901 est déjà pris par `wslrelay.exe`. Le tunnel utilise donc le port local 15901 (même principe que `-L 5901:localhost:5901`).

```powershell
ssh -L 15901:localhost:5901 diop@172.22.100.238
```

![Figure 5 : Création du tunnel ssh -L 15901:localhost:5901 depuis Windows](captures/05-creation-du-tunnel-ssh-l-15901-localhost-5901.png)
*Figure 5 : Création du tunnel ssh -L 15901:localhost:5901 depuis Windows*

La preuve du passage par le tunnel : `Xtigervnc` (5901) est connecté à un port local appartenant à `sshd`, et `auth.log` enregistre l'ouverture de la session SSH.

![Figure 6 : Viewer connecté par le tunnel et preuve dans auth.log](captures/06-viewer-connecte-par-le-tunnel-et-preuve-dans.png)
*Figure 6 : Viewer connecté par le tunnel et preuve dans auth.log*

## Partie B : accès web avec noVNC

### B.1 Installation de noVNC et websockify

```bash
cd /opt && sudo git clone https://github.com/novnc/noVNC.git
sudo apt install websockify      # pip3 refusé sur Ubuntu 24.04 (PEP 668)
```

![Figure 7 : Clonage de noVNC dans /opt](captures/07-clonage-de-novnc-dans-opt.png)
*Figure 7 : Clonage de noVNC dans /opt*

![Figure 8 : Websockify : échec de pip3, installation par apt](captures/08-websockify-echec-de-pip3-installation-par-apt.png)
*Figure 8 : Websockify : échec de pip3, installation par apt*

### B.2 à B.4 Lancement de noVNC

```bash
cd /opt/noVNC && ./utils/novnc_proxy --vnc localhost:5901
```

![Figure 9 : ./utils/novnc_proxy --vnc localhost:5901](captures/09-utils-novnc-proxy-vnc-localhost-5901.png)
*Figure 9 : ./utils/novnc_proxy --vnc localhost:5901*

Le bureau XFCE s'affiche dans le navigateur sur `http://172.22.100.238:6080/vnc.html`. Websockify fait le pont entre WebSocket (6080) et le serveur VNC (5901).

![Figure 10 : Bureau XFCE dans le navigateur : http://172.22.100.238:6080/vnc.html](captures/10-bureau-xfce-dans-le-navigateur-http-172-22-100.png)
*Figure 10 : Bureau XFCE dans le navigateur : http://172.22.100.238:6080/vnc.html*

### B.5 Tunnel SSH pour noVNC

```powershell
ssh -L 16080:localhost:6080 diop@172.22.100.238
```

![Figure 11 : noVNC à travers le tunnel : http://localhost:16080/vnc.html](captures/11-novnc-a-travers-le-tunnel-http-localhost-16080.png)
*Figure 11 : noVNC à travers le tunnel : http://localhost:16080/vnc.html*

### B.6 Démarrage automatique (systemd)

Deux services reprennent toutes les corrections manuelles : `vncserver@.service` (instance `vncserver@:1`) et `novnc.service`.

![Figure 12 : Services vncserver@.service et novnc.service (enabled)](captures/12-services-vncserver-service-et-novnc-service.png)
*Figure 12 : Services vncserver@.service et novnc.service (enabled)*

Après `wsl --shutdown` puis relance d'Ubuntu, les deux services sont `active (running)` et les ports 5901 et 6080 sont en écoute, sans aucune intervention.

![Figure 13 : Test : wsl --shutdown puis relance d'Ubuntu](captures/13-test-wsl-shutdown-puis-relance-d-ubuntu.png)
*Figure 13 : Test : wsl --shutdown puis relance d'Ubuntu*

## Problèmes rencontrés et solutions

| Problème | Solution |
|---|---|
| Ubuntu absent de WSL | `wsl --install -d Ubuntu-24.04`, `systemd=true` et nom `srv-vnc` dans `/etc/wsl.conf` |
| « Xtigervnc did not start up » : `/tmp/.X11-unix` en lecture seule (WSLg) | `sudo mount -o remount,rw /tmp/.X11-unix`, intégré ensuite au service systemd |
| Sans `xstartup`, la session par défaut s'arrête et tue le serveur | `~/.vnc/xstartup` lançant XFCE |
| `startxfce4 &` rend la main et TigerVNC s'arrête | `touch ~/.Xresources` et ajout de `wait` |
| Bureau noir : GTK choisit Wayland (WSLg) | `unset WAYLAND_DISPLAY`, `GDK_BACKEND=x11`, `XDG_SESSION_TYPE=x11` |
| Écoute seulement sur `127.0.0.1:5901` | `vncserver :1 -localhost no` |
| Ports 5901 et 6080 déjà tenus par `wslrelay.exe` sous Windows | Ports locaux dédiés aux tunnels : 15901 et 16080 |
| `pip3 install websockify` refusé (PEP 668) | `sudo apt install websockify` |
| WSL éteint la distribution après la dernière session | Garder une session WSL ouverte ; les services repartent à chaque démarrage |

## Questions de réflexion (résumé)

1. **Rôle de websockify :** un navigateur ne sait pas ouvrir de connexion TCP brute. Websockify traduit le WebSocket du navigateur (6080) en TCP vers le serveur VNC (5901) et sert les fichiers de noVNC.
2. **noVNC et clients natifs :** noVNC est une application HTML5 qui passe par WebSocket et un proxy ; un client natif parle RFB directement et offre plus de fonctions.
3. **Avantages et limites :** rien à installer côté client et un seul port web, mais un composant de plus, du HTTP non chiffré par défaut et des performances moindres. noVNC doit donc être protégé par HTTPS ou par un tunnel SSH.

## Conclusion

Le TP a été réalisé de bout en bout : serveur TigerVNC avec XFCE, connexion par TigerVNC Viewer, tunnel SSH prouvé dans `auth.log`, accès web par noVNC (direct et via tunnel) et démarrage automatique vérifié après redémarrage. L'environnement WSL a imposé plusieurs adaptations, ce qui montre qu'une procédure doit toujours être vérifiée sur la plateforme réelle.
