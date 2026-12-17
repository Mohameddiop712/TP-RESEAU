# TP Réseaux : Services Réseaux Avancés

**Cours :** Services Réseaux Avancés, L3 GLSI, DGI-ESP / UCAD, année 2026-2027  
**Enseignant :** Dr GUEYE  
**Étudiant :** Mohamadou Ndiouma DIOP

Ce dépôt regroupe mes comptes rendus de TP sur l'accès à distance et sur les services DNS et DHCP. Chaque dossier contient un `README.md` qui résume le TP avec ses captures, le rapport complet en PDF et un dossier `captures/`.

## Sommaire des TP

| TP | Sujet | Date | Points clés | Rapport |
|---|---|---|---|---|
| [TP SSH](TP_SSH/README.md) | Mise en place du protocole SSH | 3/12/2026 | OpenSSH, empreinte du serveur, authentification par clés, tunnels vers Apache et MariaDB | [PDF](TP_SSH/TP_SSH_Rapport_DIOP.pdf) |
| [TP RDP](TP_RDP/README.md) | Configuration et utilisation de Remote Desktop Protocol | 25-26/11/2026 | Serveur RDP Windows 11 Pro, NLA et TLS, mstsc vers xrdp, Remmina, VRDE VirtualBox, analyse de sécurité | [PDF](TP_RDP/TP_RDP_Rapport_DIOP.pdf) |
| [TP VNC](TP_VNC/README.md) | Configuration et utilisation de VNC et noVNC | 2/12/2026 | TigerVNC et XFCE, tunnel SSH, noVNC et websockify, services systemd | [PDF](TP_VNC/TP_VNC_noVNC_Rapport_DIOP.pdf) |
| [TP DNS](TP_DNS/README.md) | Mise en place et sécurisation d'un service DNS | 16/12/2026 | BIND9 primaire et secondaire, cache, zones directe et inverse, Kea DHCP, TSIG, pare-feu | [PDF](TP_DNS/TP_DNS_Rapport_DIOP.pdf) |

## Structure du dépôt

```
TP-RESEAU/
├── README.md
├── TP_SSH/
│   ├── README.md
│   ├── TP_SSH_Rapport_DIOP.pdf
│   └── captures/
├── TP_RDP/
│   ├── README.md
│   ├── TP_RDP_Rapport_DIOP.pdf
│   └── captures/
├── TP_VNC/
│   ├── README.md
│   ├── TP_VNC_noVNC_Rapport_DIOP.pdf
│   └── captures/
└── TP_DNS/
    ├── README.md
    ├── TP_DNS_Rapport_DIOP.pdf
    ├── captures/
    └── configurations/
```
