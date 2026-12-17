# TP DNS : Mise en place et sécurisation d'un service DNS

> **Cours :** Services Réseaux Avancés (Dr GUEYE), L3 GLSI, DGI-ESP / UCAD, 2026-2027  
> **Réalisé par :** Mohamadou Ndiouma DIOP (groupe 35), le 16 décembre 2026  
> **Rapport complet :** [TP_DNS_Rapport_DIOP.pdf](TP_DNS_Rapport_DIOP.pdf)

## Objectif

Construire le service DNS complet du réseau `groupe35.lab` avec BIND9, le distribuer automatiquement par DHCP (Kea), le rendre tolérant à une panne grâce à un serveur secondaire, puis le sécuriser.

## Environnement

![Figure 1 : Architecture du réseau du groupe 35](captures/01-architecture-du-reseau-du-groupe-35.png)
*Figure 1 : Architecture du réseau du groupe 35*

| Machine | Adresse | Rôle |
|---|---|---|
| ns1 | 192.168.35.10 | DNS primaire et cache récursif (BIND 9.20) |
| ns2 | 192.168.35.11 | DNS secondaire (BIND 9.20) |
| dhcp | 192.168.35.5 | Serveur DHCP (Kea 3.0.3) |
| srv-web | 192.168.35.20 | Serveur SSH et noVNC |
| client1 | 192.168.35.100 | Client DHCP (adresse réservée) |

Cinq VM Ubuntu Server 26.04.1 LTS sous VirtualBox : `enp0s3` en NAT, `enp0s8` sur le réseau interne DNS-LAB. Aucun mot de passe ni secret TSIG n'apparaît dans les captures ou les fichiers.

## 1. Cache récursif

ns1 transmet les demandes extérieures à ses redirecteurs (1.1.1.1 et 8.8.8.8) et garde les réponses. Une ACL réserve ce service au réseau du TP.

![Figure 9 : Fichier /etc/bind/named.conf.options de ns1 (état final)](captures/09-fichier-etc-bind-named-conf-options-de-ns1-etat.png)
*Figure 9 : Fichier /etc/bind/named.conf.options de ns1 (état final)*

```bash
sudo rndc flush
dig @192.168.35.10 google.com
dig @192.168.35.10 google.com
```

La première requête prend **711 ms**, la deuxième **5 ms**. Le TTL passe de 228 à 223 en 5 secondes : la réponse vient du cache.

![Figure 11 : Première requête : 711 ms, TTL 228](captures/11-premiere-requete-711-ms-ttl-228.png)
*Figure 11 : Première requête : 711 ms, TTL 228*

![Figure 12 : Deuxième requête : 5 ms, TTL 223](captures/12-deuxieme-requete-5-ms-ttl-223.png)
*Figure 12 : Deuxième requête : 5 ms, TTL 223*

## 2. Zone directe

La zone contient les enregistrements SOA, NS, A, CNAME, MX et TXT.

```bash
sudo named-checkzone groupe35.lab /etc/bind/db.groupe35.lab
sudo rndc reload groupe35.lab
```

![Figure 13 : Fichier de la zone directe et validation par named-checkzone (état final)](captures/13-fichier-de-la-zone-directe-et-validation-par.png)
*Figure 13 : Fichier de la zone directe et validation par named-checkzone (état final)*

Le drapeau `aa` montre que ns1 fait autorité. L'alias `ssh` renvoie vers srv-web.

![Figure 15 : Résolution de ssh.groupe35.lab : CNAME, puis A](captures/15-resolution-de-ssh-groupe35-lab-cname-puis-a.png)
*Figure 15 : Résolution de ssh.groupe35.lab : CNAME, puis A*

### Connexion par le nom

![Figure 19 : Connexion SSH depuis client1 par le nom ssh.groupe35.lab (extrait du début de la session)](captures/19-connexion-ssh-depuis-client1-par-le-nom-ssh.png)
*Figure 19 : Connexion SSH depuis client1 par le nom ssh.groupe35.lab (extrait du début de la session)*

![Figure 20 : La machine atteinte est srv-web, 192.168.35.20 (fin de la même session)](captures/20-la-machine-atteinte-est-srv-web-192-168-35-20.png)
*Figure 20 : La machine atteinte est srv-web, 192.168.35.20 (fin de la même session)*

Pour noVNC, le navigateur passe par un proxy SOCKS ouvert à travers client1 : le nom est donc résolu par le DNS du TP.

![Figure 22 : Bureau de srv-web dans le navigateur, à l'adresse novnc.groupe35.lab:6080](captures/22-bureau-de-srv-web-dans-le-navigateur-a-l-adresse.png)
*Figure 22 : Bureau de srv-web dans le navigateur, à l'adresse novnc.groupe35.lab:6080*

## 3. Zone inverse

![Figure 24 : Fichier de la zone inverse et validation (état final)](captures/24-fichier-de-la-zone-inverse-et-validation-etat.png)
*Figure 24 : Fichier de la zone inverse et validation (état final)*

```bash
dig @192.168.35.10 -x 192.168.35.10
```

![Figure 25 : 192.168.35.10 correspond à ns1.groupe35.lab](captures/25-192-168-35-10-correspond-a-ns1-groupe35-lab.png)
*Figure 25 : 192.168.35.10 correspond à ns1.groupe35.lab*

## 4. Intégration de Kea DHCP

Kea distribue l'adresse, les deux serveurs DNS et le domaine. client1 est reconnu par son adresse MAC.

![Figure 30 : Configuration de Kea, première partie : interface, plage et réservation](captures/30-configuration-de-kea-premiere-partie-interface.png)
*Figure 30 : Configuration de Kea, première partie : interface, plage et réservation*

![Figure 34 : client1 reçoit son adresse, les deux serveurs DNS et le domaine groupe35.lab](captures/34-client1-recoit-son-adresse-les-deux-serveurs-dns.png)
*Figure 34 : client1 reçoit son adresse, les deux serveurs DNS et le domaine groupe35.lab*

Le nom court suffit pour joindre srv-web :

![Figure 35 : Ping de srv-web par son nom court, 0 % de perte](captures/35-ping-de-srv-web-par-son-nom-court-0-de-perte.png)
*Figure 35 : Ping de srv-web par son nom court, 0 % de perte*

## 5. Serveur secondaire

ns2 copie les zones depuis ns1. Après l'ajout de client1 sur ns1 et l'augmentation du serial, ns2 se met à jour sans intervention.

![Figure 38 : Transfert initial des deux zones vers ns2](captures/38-transfert-initial-des-deux-zones-vers-ns2.png)
*Figure 38 : Transfert initial des deux zones vers ns2*

![Figure 42 : ns2 a récupéré le serial 2026121603 et connaît client1, sans intervention](captures/42-ns2-a-recupere-le-serial-2026121603-et-connait.png)
*Figure 42 : ns2 a récupéré le serial 2026121603 et connaît client1, sans intervention*

Un transfert de zone demandé par client1 est refusé par les deux serveurs :

![Figure 43 : AXFR refusé à client1 par les deux serveurs](captures/43-axfr-refuse-a-client1-par-les-deux-serveurs.png)
*Figure 43 : AXFR refusé à client1 par les deux serveurs*

Quand le service DNS de ns1 est arrêté, client1 bascule sur ns2 et la résolution continue :

![Figure 46 : Pendant la panne, client1 bascule sur ns2 et la résolution continue](captures/46-pendant-la-panne-client1-bascule-sur-ns2-et-la.png)
*Figure 46 : Pendant la panne, client1 bascule sur ns2 et la résolution continue*

## 6. Sécurisation

**TSIG :** les transferts exigent une clé partagée. Sans elle, même ns2 est refusé.

![Figure 48 : ns1 : le transfert exige désormais la clé transfert-g35](captures/48-ns1-le-transfert-exige-desormais-la-cle.png)
*Figure 48 : ns1 : le transfert exige désormais la clé transfert-g35*

![Figure 50 : AXFR sans la clé, puis avec la clé](captures/50-axfr-sans-la-cle-puis-avec-la-cle.png)
*Figure 50 : AXFR sans la clé, puis avec la clé*

**Version masquée** sur les deux serveurs :

![Figure 54 : Après : les deux serveurs répondent « none »](captures/54-apres-les-deux-serveurs-repondent-none.png)
*Figure 54 : Après : les deux serveurs répondent « none »*

**Port 53** ouvert en UDP et en TCP, uniquement pour `192.168.35.0/24` :

![Figure 55 : Règles du pare-feu sur ns1](captures/55-regles-du-pare-feu-sur-ns1.png)
*Figure 55 : Règles du pare-feu sur ns1*

**Journaux :** notification, transfert signé, puis tentative refusée de client1.

![Figure 59 : Journal de ns1 : notification, transfert signé, puis refus](captures/59-journal-de-ns1-notification-transfert-signe-puis.png)
*Figure 59 : Journal de ns1 : notification, transfert signé, puis refus*

## Problèmes rencontrés et solutions

| Problème | Solution |
|---|---|
| Netplan : « Cannot find unique matching interface » après clonage | Écarter `00-installer-config.yaml`, qui visait la MAC de la machine modèle |
| Kea actif mais sans interface d'écoute | Remplacer la configuration d'exemple : interface `enp0s8`, réseau 192.168.35.0/24 |
| Domaine envoyé par Kea ignoré par client1 | `use-domains: true` dans Netplan |
| ns2 répond NXDOMAIN pour la zone | Redémarrer named, lancé avant la modification de sa configuration |
| client1 avait `.100` sans réservation | Réservation liée à la MAC dans Kea |
| `dig -k` : « permission denied », même en root (AppArmor) | Copie temporaire de la clé hors de `/etc/bind`, détruite après le test |

## Limites

- Le blocage du port 53 depuis un autre réseau n'a pas été testé, seules les règles sont montrées.
- Les machines n'ont pas été redémarrées après la configuration.
- ns2 n'a pas d'ACL explicite comme ns1 : son pare-feu limite le port 53 au réseau du TP.

## Fichiers de configuration

Les fichiers finaux de chaque machine sont dans [configurations/](configurations/). La clé TSIG n'est pas publiée.

## Conclusion

Le réseau `groupe35.lab` dispose d'un DNS complet : client1 reçoit tout automatiquement, joint les services par leur nom, et la panne de ns1 n'interrompt pas la résolution. Kea et ns2 ont montré qu'un service « active (running) » n'est pas forcément un service qui fonctionne : seul un test réel permet de conclure.
