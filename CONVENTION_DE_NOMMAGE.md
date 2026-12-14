# Convention de nommage — Infrastructure CLAAS (Groupe 4)

---

## 1. Domaine Active Directory

* **Nom de domaine local (FQDN) :** `claas.lan`
* **Nom NetBIOS :** `CLAAS`
* **Racine de l'annuaire :** `DC=claas,DC=lan`

---

## 2. Machines Virtuelles (Proxmox) & Hôtes Réseau

### 2.1. Nommage des VMs dans Proxmox VE

* **Format :** `GRP<NUMERO>-<TYPE>-<OS/ROLE>-<IDENTIFIANT>`
* **Exemples déployés :**
  * Pare-feu : `GRP4-FW-PfSense1`, `GRP4-FW-PfSense2`
  * Serveurs Windows : `GRP4-SRV-WIN-DC1`, `GRP4-SRV-WIN-CORE`, `GRP4-SRV-WIN-DATAS`
  * Serveurs Linux (Debian) : `GRP4-SRV-DEB-ZABBIX`, `GRP4-SRV-DEB-GLPI`, `GRP4-SRV-DEB-DOCKER`
  * Serveur de sauvegarde : `GRP4-SRV-BCKUP-VEEAM`
  * Postes clients de maquette : `GRP4-CLI-WIN-ADM`, `GRP4-CLI-WIN-SITEB`

### 2.2. Nommage interne (Hostname Windows / Linux dans le domaine)

* **Format Serveur :** `<TYPE>-<OS/ROLE>-<IDENTIFIANT>`
  * *Exemples dans l'AD :* `SRV-WIN-DATAS`, `SRV-BCKUP-VEEAM`, `SRV-WIN-DC1`, `SRV-WIN-CORE`, `SRV-DEB-ZABBIX`, `SRV-DEB-GLPI`, `SRV-DEB-DOCKER`
* **Format Poste Client (Parc utilisateurs) :** `<TYPE_POSTE>-<SERVICE>-<NUMERO>`
  * **Types de poste :** `DK` (Desktop / Poste fixe), `LP` (Laptop / Ordinateur portable)
  * *Exemples :* `DK-COMPTA-01`, `LP-RH-01`
* **Format Poste Client (Maquette / Administration) :** `CLI-WIN-<ROLE/SITE>`
  * *Exemples :* `CLI-WIN-ADM`, `CLI-WIN-SITEB`

---

## 3. Utilisateurs, Comptes d'Administration et Comptes de Service

### 3.1. Utilisateurs standards (Active Directory)

* **Identifiant de connexion (Login / UPN) :**
  * **Format :** `p.nom` (`p.nom@claas.lan` / `CLAAS\p.nom`)
  * *Exemples :* `j.taylor` (Jessica Taylor), `a.charpentier` (Axel Charpentier)
  * **Gestion des homonymes :** Utilisation des 2 premières lettres du prénom (`pr.nom`)
* **Nom complet (Display Name) :**
  * **Format :** `Prénom Nom`
  * *Exemples :* `Jessica Taylor`, `Robert White`, `Jennifer Lee`, `Christopher Harris`, `Axel Charpentier`, `Pierre ZAWODNY`, `Adama INJAI`

### 3.2. Comptes d'administration (AD et serveurs Linux)

* **Comptes d'administration Active Directory :**
  * **Identifiant de connexion (Login) :** `adm-<trigramme_ou_identifiant>` (`@claas.lan`)
    * *Exemple :* `adm-cpr`
  * **Nom complet (Display Name) :** `Admin <Prénom>`
    * *Exemples :* `Admin Pierre`, `Admin Axel`, `Admin Adama`
* **Comptes d'administration locaux Linux (Debian) :**
  * **Format :** `adm-<role_serveur>`
  * *Exemple :* `adm-zabbix`

### 3.3. Comptes de service (OU `COMPTES DE SERVICE`)

* **Format :** `adm-<solution>` (`@claas.lan`)
* *Exemples :* `adm-glpi` (liaison LDAP GLPI), `adm-veeam` (sauvegardes Veeam), `adm-zabbix`

---

## 4. Arborescence des Unités d'Organisation (OU)

L'annuaire `claas.lan` est structuré autour d'une OU racine dédiée à l'entreprise (`claas`), découpée par **Site** puis par **Type d'objet** et **Service/Département** :

```text
claas.lan
└── claas
    ├── COMPTES DE SERVICE
    ├── Site Principal
    │   ├── COMPUTERS
    │   │   ├── Comptabilite
    │   │   ├── Developpement
    │   │   ├── Direction
    │   │   ├── Informatique
    │   │   ├── Marketing
    │   │   ├── RH
    │   │   └── SAV
    │   ├── Ordinateurs
    │   ├── SERVEURS
    │   └── USERS
    │       ├── Administrateurs
    │       ├── Comptabilite
    │       ├── Developpement
    │       ├── Direction
    │       ├── GROUPES
    │       ├── Informatique
    │       ├── Marketing
    │       ├── RH
    │       └── SAV
    └── Site Secondaire
        ├── COMPUTERS
        └── USERS
```

### Codes des services / départements retenus dans l'AD

| Service / Département | Nom de l'OU | Code court (Postes / Groupes) |
| :--- | :--- | :--- |
| Administration IT | `Administrateurs` | `ADM` |
| Comptabilité | `Comptabilite` | `COMPTA` |
| Développement | `Developpement` | `DEV` |
| Direction | `Direction` | `DIR` |
| Informatique | `Informatique` | `INFO` |
| Marketing | `Marketing` | `MKT` |
| Ressources Humaines | `RH` | `RH` |
| Service Après-Vente | `SAV` | `SAV` |

---

## 5. Groupes de sécurité Active Directory

Les groupes globaux sont centralisés dans l'OU `GROUPES` (`claas.lan/claas/Site Principal/USERS/GROUPES`).

* **Format Groupe Global par Service :** `GG_<Nom_Service>`
  * *Préfixe :* `GG_` (Groupe Global)
  * *Exemples déployés :* `GG_Informatique`, `GG_Comptabilite`, `GG_Developpement`, `GG_Direction`, `GG_Marketing`, `GG_RH`, `GG_SAV`

---

## 6. Stratégies de Groupe (GPO)

Les stratégies de groupe suivent le principe **AGDLP** et distinguent explicitement par un préfixe les paramètres **Ordinateur (`C_`)** des paramètres **Utilisateur (`U_`)** :

* **Format :** `<CIBLE>_<Description_Action>`
  * `C_` : Stratégie ciblant les **Ordinateurs** (*Computer Configuration*)
  * `U_` : Stratégie ciblant les **Utilisateurs** (*User Configuration*)
* **Exemples déployés dans la console GPMC :**
  * **GPO Ordinateurs (`C_`) :**
    * `C_Admins_Locaux`
    * `C_Bureau_A_Distance`
    * `C_Parametres_Postes`
    * `C_Restrictions_Installation_Heure`
  * **GPO Utilisateurs (`U_`) :**
    * `U_Fond_Ecran`
    * `U_Horaires_Session`
    * `U_Imprimante_COMMUN`
    * `U_Lecteurs_Reseau`
    * `U_Logiciels_Comptabilite`
    * `U_Redirection_Documents`
    * `U_Restrictions_Salaries`
  * **GPO de déploiement applicatif :**
    * `Deploiement GLPI Agent`

---

## 7. Objets Réseau & Pare-feu (pfSense)

### 7.1. Règles de flux (Matrice de filtrage)

* **Format :** `F-<NUMERO>`
* *Exemples validés :* `F-01` à `F-18`

### 7.2. Alias pfSense

* **Hôtes (`Host(s)`) :** `IP_<ROLE>` (ex. : `IP_ADM`, `IP_DC`, `IP_ZABBIX`, `IP_GLPI`, `IP_DOCKER`, `IP_DATAS`, `IP_VEEAM`, `IP_SITEB`)
* **Réseaux (`Network(s)`) :** `RESEAUX_LAB`, `RFC1918`
* **Ports (`Port(s)`) :** `PORTS_<SERVICE>` (ex. : `PORTS_AD`, `PORTS_ADMIN`, `PORTS_WEB`, `PORTS_ZABBIX`, `PORTS_VEEAM`)
