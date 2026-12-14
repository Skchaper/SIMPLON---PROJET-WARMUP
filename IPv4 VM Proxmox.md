MDP par défaut : Azerty1*  

**Réseau principal 10.0.0.0/24**  
**Plage DHCP1 :** 10.0.0.50 à 10.0.0.200 | garder : 10.0.0.1 à 10.0.0.49 pour les serveurs et .254 pour la passerelle  
**Réseau secondaire 10.0.1.0/24**  
**Plage DHCP2 :** 10.0.1.50 à 10.0.1.200 | garder : 10.0.1.1 à 10.0.1.49 pour les serveurs et 1.254 pour la passerelle  

Domaine Active Directory : claas.lan  
Hébergeur domaine web : duckdns  

**4001** - AD | DNS | DHCP | WDS | RDS - GRP4-SRV-WIN-DC1 - **10.4.20.11**  

**4002** - AD CORE - GR4-SRV-WIN-CORE - **10.4.20.12**  

**4003** - Firewall PfSense - GRP4-FW-Pfsense1 - **10.0.0.254 - LAN | Une passerelle par VLAN** 

**4004** - Supervision Zabbix Debian 13 - GRP4-SRV-DEB-ZABBIX - **10.4.30.11**  

**4005** - Gestion de parc (ticketing, inventaire, ...) GLPI Debian 13 - GRP4-SRV-DEB-GLPI - **10.4.30.12**  

**4006** - Conteneurs DOCKER Debian 13 - GRP4-SRV-DEB-DOCKER - **10.4.30.13**  

**4007** - Serveur de fichier | WSUS (Windows Server) - GRP4-SRV-WIN-DATAS - **10.4.40.10**  

**4008** - PC Client administrateur - GRP4-CLI-WIN-ADM - **10.4.10.10**  

**4009** - PC Client utilisateur (test GPO, etc.) - GRP4-CLI-WIN-SITEB - **10.40.10.10**  

**4010** - Firewall2 PfSense - GRP4-FW-PfSense2 - **10.40.0.254 - LAN | Une passerelle par VLAN**   

**4011** - Serveur de Sauvegardes Veeam - GRP4-SRV-BCKUP-VEEAM - **10.4.50.10**  
