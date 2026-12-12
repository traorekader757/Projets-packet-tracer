# Projets-packet-tracer

Mes travaux pratiques Cisco Packet Tracer.

## Projet 1 : Les serveurs DNS, DHCP, FTP

**Fichier :** `Les serveurs DNS, DHCP, FTP.pkt`

### Objectif
Mettre en place un réseau local avec trois services :
- **DHCP** : attribution automatique des adresses IP aux postes
- **DNS** : résolution des noms de domaine en adresses IP
- **FTP** : transfert de fichiers entre un client et le serveur

### Topologie
![Topologie du réseau](topologie.png)


### Configuration
- **Réseau :** [ex. 192.168.1.0/24]
- **Plage DHCP :** [ex. 192.168.1.10 à 192.168.1.100]
- **Nom de domaine DNS :** [ex. monsite.local → 192.168.1.2]
- **FTP :** utilisateur `[...]`, mot de passe `[...]`

### Comment tester
1. Télécharger le fichier `.pkt` (bouton *Download raw file*).
2. L'ouvrir avec Cisco Packet Tracer (version [...] ou plus récente).
3. Sur un PC, vérifier dans *Desktop → IP Configuration* que l'adresse est obtenue en DHCP.
4. Dans *Command Prompt*, tester le DNS : `ping monsite.local`
5. Tester le FTP : `ftp 192.168.1.2`

### Auteur
[Traore Abdul Kader], [Université virtuelle de côte d'Ivoire ]
