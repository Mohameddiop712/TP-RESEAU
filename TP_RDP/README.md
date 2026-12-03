# TP RDP : Configuration et utilisation de Remote Desktop Protocol

> **Cours :** Services Réseaux Avancés (Dr GUEYE), L3 GLSI, DGI-ESP / UCAD, 2026-2027  
> **Réalisé par :** Mohamadou Ndiouma DIOP, les 25 et 26 novembre 2026  
> **Rapport complet (33 pages) :** [TP_RDP_Rapport_DIOP.pdf](TP_RDP_Rapport_DIOP.pdf)

## Objectif

Configurer un serveur RDP Windows, s'y connecter depuis un client Windows (`mstsc`) et un client Linux (Remmina), puis utiliser le serveur RDP intégré à VirtualBox (VRDE) pour accéder à une machine virtuelle.

La sécurité d'une connexion RDP repose sur **TLS** (canal chiffré, certificat du serveur) et **NLA** (authentification avant la création de la session graphique).

## Environnement

| Élément | Configuration |
|---|---|
| PC hôte (serveur RDP Windows) | Windows 11 Pro 26H2, build 26300 |
| Virtualisation | Oracle VirtualBox 7.2.22 + Extension Pack |
| Machine virtuelle | Ubuntu 26.10, carte NAT + carte Host-Only `192.168.56.101/24` |
| Clients RDP | Remmina 1.4.43 (FreeRDP) dans la VM, `mstsc` sous Windows |
| Serveurs RDP | TermService (Windows, 3389), xrdp 0.10.6 + XFCE (VM, 3389), VRDE (hôte, 3390) |
| Comptes | `rdpuser` (compte local Windows dédié), `tpxrdp` (compte Linux dédié à xrdp) |

Toutes les connexions passent par le réseau privé Host-Only `192.168.56.0/24`. Le TP a été réalisé sur un seul PC et une VM ; les écarts imposés par cette contrainte sont signalés ci-dessous.

## Partie 1 : activer le Bureau à distance sur Windows

Vérification de l'édition (le rôle serveur RDP n'existe qu'en Pro, Enterprise et Education) :

![Figure 1 : Paramètres > Système > Informations système : Windows 11 Pro 26H2](captures/01-parametres-systeme-informations-systeme-windows.png)
*Figure 1 : Paramètres > Système > Informations système : Windows 11 Pro 26H2*

![Figure 2 : Édition vérifiée en ligne de commande (ProductName erroné, Caption WMI correcte)](captures/02-edition-verifiee-en-ligne-de-commande.png)
*Figure 2 : Édition vérifiée en ligne de commande (ProductName erroné, Caption WMI correcte)*

Activation du Bureau à distance, NLA obligatoire, port 3389 :

```powershell
Get-ItemProperty 'HKLM:\SYSTEM\CurrentControlSet\Control\Terminal Server' | Format-List fDenyTSConnections
Get-ItemProperty 'HKLM:\SYSTEM\CurrentControlSet\Control\Terminal Server\WinStations\RDP-Tcp' |
  Format-List UserAuthentication, SecurityLayer, PortNumber, MinEncryptionLevel
```

Résultat : `fDenyTSConnections = 0`, `UserAuthentication = 1` (NLA), `SecurityLayer = 2` (TLS), `PortNumber = 3389`.

![Figure 3 : Bureau à distance activé (Remote Desktop : On)](captures/03-bureau-a-distance-active-remote-desktop-on.png)
*Figure 3 : Bureau à distance activé (Remote Desktop : On)*

![Figure 4 : NLA obligatoire et port 3389](captures/04-nla-obligatoire-et-port-3389.png)
*Figure 4 : NLA obligatoire et port 3389*

![Figure 5 : Valeurs de registre de RDP : RDP actif, NLA, TLS, port 3389](captures/05-valeurs-de-registre-de-rdp-rdp-actif-nla-tls.png)
*Figure 5 : Valeurs de registre de RDP : RDP actif, NLA, TLS, port 3389*

Service, port d'écoute et adresse de la machine :

![Figure 6 : Services TermService, SessionEnv et UmRdpService en cours d'exécution](captures/06-services-termservice-sessionenv-et-umrdpservice.png)
*Figure 6 : Services TermService, SessionEnv et UmRdpService en cours d'exécution*

![Figure 7 : Port 3389 en écoute (TCP/UDP), processus TermService](captures/07-port-3389-en-ecoute-tcp-udp-processus.png)
*Figure 7 : Port 3389 en écoute (TCP/UDP), processus TermService*

![Figure 8 : Adresses IPv4, profil réseau et nom d'hôte](captures/08-adresses-ipv4-profil-reseau-et-nom-d-hote.png)
*Figure 8 : Adresses IPv4, profil réseau et nom d'hôte*

Utilisateurs autorisés (compte dédié `rdpuser`) et pare-feu :

![Figure 9 : Fenêtre « Remote Desktop Users » : rdpuser autorisé](captures/09-fenetre-remote-desktop-users-rdpuser-autorise.png)
*Figure 9 : Fenêtre « Remote Desktop Users » : rdpuser autorisé*

![Figure 10 : Membres du groupe Remote Desktop Users (S-1-5-32-555)](captures/10-membres-du-groupe-remote-desktop-users-s-1-5-32.png)
*Figure 10 : Membres du groupe Remote Desktop Users (S-1-5-32-555)*

![Figure 11 : Règles de pare-feu du groupe Bureau à distance](captures/11-regles-de-pare-feu-du-groupe-bureau-a-distance.png)
*Figure 11 : Règles de pare-feu du groupe Bureau à distance*

![Figure 12 : Applications autorisées : Remote Desktop (Privé et Public)](captures/12-applications-autorisees-remote-desktop-prive-et.png)
*Figure 12 : Applications autorisées : Remote Desktop (Privé et Public)*

## Partie 2 : connexion depuis un client Windows (mstsc)

**Contrainte :** Windows 11 Pro n'autorise qu'une session interactive, donc `mstsc` ne peut pas viser le PC sur lequel il tourne. Les rôles ont été inversés : `mstsc` (Windows) se connecte au serveur **xrdp** installé dans la VM.

![Figure 13 : xrdp installé et actif dans la VM, écoute sur le port 3389](captures/13-xrdp-installe-et-actif-dans-la-vm-ecoute-sur-le.png)
*Figure 13 : xrdp installé et actif dans la VM, écoute sur le port 3389*

![Figure 14 : Test du port 3389 de la VM depuis Windows](captures/14-test-du-port-3389-de-la-vm-depuis-windows.png)
*Figure 14 : Test du port 3389 de la VM depuis Windows*

Options de connexion de `mstsc` (affichage, ressources locales, expérience) :

![Figure 15 : mstsc — onglet Général](captures/15-mstsc-onglet-general.png)
*Figure 15 : mstsc — onglet Général*

![Figure 16 : mstsc — onglet Affichage (résolution et profondeur de couleur)](captures/16-mstsc-onglet-affichage-resolution-et-profondeur.png)
*Figure 16 : mstsc — onglet Affichage (résolution et profondeur de couleur)*

![Figure 17 : mstsc — onglet Ressources locales](captures/17-mstsc-onglet-ressources-locales.png)
*Figure 17 : mstsc — onglet Ressources locales*

![Figure 18 : mstsc — Ressources locales > More… : lecteur C: partagé](captures/18-mstsc-ressources-locales-more-lecteur-c-partage.png)
*Figure 18 : mstsc — Ressources locales > More… : lecteur C: partagé*

![Figure 19 : mstsc — onglet Expérience (qualité selon la bande passante)](captures/19-mstsc-onglet-experience-qualite-selon-la-bande.png)
*Figure 19 : mstsc — onglet Expérience (qualité selon la bande passante)*

Avertissements de sécurité du client :

![Figure 20 : Avertissement à l'ouverture d'un fichier .rdp](captures/20-avertissement-a-l-ouverture-d-un-fichier-rdp.png)
*Figure 20 : Avertissement à l'ouverture d'un fichier .rdp*

![Figure 21 : Fichier .rdp non signé : redirections (Drives, Clipboard) recochées](captures/21-fichier-rdp-non-signe-redirections-drives.png)
*Figure 21 : Fichier .rdp non signé : redirections (Drives, Clipboard) recochées*

![Figure 22 : Identité du serveur non vérifiable (premier essai)](captures/22-identite-du-serveur-non-verifiable-premier-essai.png)
*Figure 22 : Identité du serveur non vérifiable (premier essai)*

Premier essai en échec et diagnostic : la clé TLS de xrdp était illisible et la session Xorg se fermait (GNOME 51 est uniquement Wayland). Correction : redémarrage de xrdp et session XFCE pour `tpxrdp`.

![Figure 23 : Écran de connexion xrdp affiché dans mstsc](captures/23-ecran-de-connexion-xrdp-affiche-dans-mstsc.png)
*Figure 23 : Écran de connexion xrdp affiché dans mstsc*

![Figure 24 : Journal xrdp : clé TLS illisible et session Xorg fermée](captures/24-journal-xrdp-cle-tls-illisible-et-session-xorg.png)
*Figure 24 : Journal xrdp : clé TLS illisible et session Xorg fermée*

Prise de contrôle à distance :

![Figure 25 : Bureau distant XFCE de tpxrdp dans mstsc](captures/25-bureau-distant-xfce-de-tpxrdp-dans-mstsc.png)
*Figure 25 : Bureau distant XFCE de tpxrdp dans mstsc*

![Figure 26 : Interaction dans la session distante : identité, connexion, lecteur et presse-papiers redirigés](captures/26-interaction-dans-la-session-distante-identite.png)
*Figure 26 : Interaction dans la session distante : identité, connexion, lecteur et presse-papiers redirigés*

Vérification du chiffrement : la connexion utilise **TLS 1.3 (AES-256-GCM)** après correction.

![Figure 27 : Journal du client mstsc : SSL non supporté puis supporté après correction](captures/27-journal-du-client-mstsc-ssl-non-supporte-puis.png)
*Figure 27 : Journal du client mstsc : SSL non supporté puis supporté après correction*

![Figure 28 : Journal xrdp : connexion TLS 1.3 (AES-256-GCM) et ouverture de session de tpxrdp](captures/28-journal-xrdp-connexion-tls-1-3-aes-256-gcm-et.png)
*Figure 28 : Journal xrdp : connexion TLS 1.3 (AES-256-GCM) et ouverture de session de tpxrdp*

## Partie 3 : connexion depuis un client Linux (Remmina)

![Figure 29 : Remmina installé et port 3389 de l'hôte joignable depuis la VM](captures/29-remmina-installe-et-port-3389-de-l-hote.png)
*Figure 29 : Remmina installé et port 3389 de l'hôte joignable depuis la VM*

![Figure 30 : Paramètres du profil Remmina (sans le champ mot de passe)](captures/30-parametres-du-profil-remmina-sans-le-champ-mot.png)
*Figure 30 : Paramètres du profil Remmina (sans le champ mot de passe)*

![Figure 31 : Profil de connexion distante dans Remmina](captures/31-profil-de-connexion-distante-dans-remmina.png)
*Figure 31 : Profil de connexion distante dans Remmina*

Windows Pro n'accepte qu'une session : la console reprend la main et la session Remmina est déconnectée.

![Figure 32 : Remmina : NLA réussie, « Another user is signed in »](captures/32-remmina-nla-reussie-another-user-is-signed-in.png)
*Figure 32 : Remmina : NLA réussie, « Another user is signed in »*

![Figure 33 : Demande de reprise de la session console, affichée dans la session distante](captures/33-demande-de-reprise-de-la-session-console.png)
*Figure 33 : Demande de reprise de la session console, affichée dans la session distante*

![Figure 34 : Déconnexion de Remmina provoquée par la reprise console](captures/34-deconnexion-de-remmina-provoquee-par-la-reprise.png)
*Figure 34 : Déconnexion de Remmina provoquée par la reprise console*

![Figure 35 : Session Windows de rdpuser affichée dans Remmina (assistant de première connexion)](captures/35-session-windows-de-rdpuser-affichee-dans-remmina.png)
*Figure 35 : Session Windows de rdpuser affichée dans Remmina (assistant de première connexion)*

Preuves de la connexion côté Windows (`qwinsta`, événements 4624 de type 10) :

![Figure 36 : qwinsta pendant la session : rdpuser actif sur rdp-tcp#0](captures/36-qwinsta-pendant-la-session-rdpuser-actif-sur-rdp.png)
*Figure 36 : qwinsta pendant la session : rdpuser actif sur rdp-tcp#0*

![Figure 37 : Événements 4624 type 10 depuis 192.168.56.101 et journal LocalSessionManager](captures/37-evenements-4624-type-10-depuis-192-168-56-101-et.png)
*Figure 37 : Événements 4624 type 10 depuis 192.168.56.101 et journal LocalSessionManager*

## Partie 4 : serveur RDP de VirtualBox (VRDE)

Le port 3389 étant déjà utilisé par TermService, VRDE a été configuré sur le port 3390.

![Figure 38 : Échec de VRDE sur 3389, port déjà utilisé par TermService](captures/38-echec-de-vrde-sur-3389-port-deja-utilise-par.png)
*Figure 38 : Échec de VRDE sur 3389, port déjà utilisé par TermService*

![Figure 39 : Configuration VRDE : port 3390, adresse 192.168.56.1, authentification null](captures/39-configuration-vrde-port-3390-adresse-192-168-56.png)
*Figure 39 : Configuration VRDE : port 3390, adresse 192.168.56.1, authentification null*

![Figure 40 : VirtualBox : « Remote Desktop Server Port: 3390 »](captures/40-virtualbox-remote-desktop-server-port-3390.png)
*Figure 40 : VirtualBox : « Remote Desktop Server Port: 3390 »*

![Figure 41 : Paramètres > Display > Remote Display : authentification Null](captures/41-parametres-display-remote-display.png)
*Figure 41 : Paramètres > Display > Remote Display : authentification Null*

Test avec le client Bureau à distance de Windows :

![Figure 42 : Certificat auto-généré par VRDE](captures/42-certificat-auto-genere-par-vrde.png)
*Figure 42 : Certificat auto-généré par VRDE*

![Figure 43 : Console de la VM pilotée via VRDE dans mstsc, sans mot de passe](captures/43-console-de-la-vm-pilotee-via-vrde-dans-mstsc.png)
*Figure 43 : Console de la VM pilotée via VRDE dans mstsc, sans mot de passe*

**Faille constatée :** avec l'authentification « Null », la console de la VM est accessible **sans aucun identifiant**. VRDE a été désactivé après le test.

![Figure 44 : Connexion VRDE active : authentification null, aucun utilisateur](captures/44-connexion-vrde-active-authentification-null.png)
*Figure 44 : Connexion VRDE active : authentification null, aucun utilisateur*

![Figure 45 : VRDE désactivé après le test](captures/45-vrde-desactive-apres-le-test.png)
*Figure 45 : VRDE désactivé après le test*

## Problèmes rencontrés et solutions

| Problème | Cause | Solution |
|---|---|---|
| Compte Microsoft refusé par Remmina (« Cannot find KDC for realm GMAIL.COM ») | FreeRDP tente Kerberos pour le domaine de l'adresse e-mail | Compte local dédié `rdpuser` |
| `ProductName` indique « Windows 10 Pro » | Valeur de registre non mise à jour par Windows 11 | Vérification par WMI et Paramètres |
| `mstsc` impossible vers le même PC | Une seule session interactive sous Windows Pro | Rôles inversés : `mstsc` vers xrdp dans la VM |
| Session Remmina coupée au bout de ~30 s | Reprise automatique de la console | Preuves par `qwinsta` et journaux d'événements |
| xrdp sans TLS (« SSL not supported ») | Clé `/etc/xrdp/key.pem` illisible | `systemctl restart xrdp`, puis TLS 1.3 |
| Session xrdp fermée après 3 s | GNOME Shell 51 uniquement Wayland | Session XFCE pour `tpxrdp` |
| VRDE : port 3389 déjà utilisé | TermService occupe 3389 | `vrdeport 3390` |

## Analyse de sécurité (résumé)

- **NLA** : à conserver, un client non authentifié n'obtient aucun écran.
- **TLS et certificats auto-signés** : ne jamais accepter un certificat sans vérifier son empreinte ; en production, certificat émis par une autorité de confiance.
- **Moindre privilège** : comptes dédiés non administrateurs, mot de passe obligatoire (`net user rdpuser /passwordreq:yes`).
- **Ne pas exposer RDP sur Internet** : passer par un VPN ou une passerelle avec MFA.
- **Pare-feu** : limiter les règles RDP au réseau d'administration (`192.168.56.0/24`).
- **VRDE** : ne jamais laisser l'authentification « Null » ; désactiver quand il ne sert pas.
- **Fichiers .rdp et redirections** : n'activer que les redirections nécessaires.
- **Désactivation après usage** : couper les services d'accès distant inutilisés.

## Conclusion

Le serveur RDP Windows 11 Pro a été configuré et vérifié (RDP actif, NLA et TLS obligatoires, compte dédié, pare-feu), puis utilisé avec trois couples client/serveur : Remmina vers Windows, `mstsc` vers xrdp, et `mstsc` vers VRDE. La contrainte d'un seul PC a fait apparaître concrètement la limite d'une session interactive de Windows Pro : la connexion Remmina vers Windows est prouvée (NLA, événements 4624, `qwinsta`) mais n'a pas pu être maintenue jusqu'au bureau complet.
