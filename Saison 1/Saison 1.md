# 📚 Résumé des Cours Fondamentaux d'Informatique

Ce document est un condensé des notions clés couvertes dans les modules de formation : des fondations matérielles aux réseaux, en passant par la sécurité et les systèmes d'exploitation.

***

## 01. Comment fonctionne un ordinateur ?

Un **ordinateur** est un système programmable qui traite l'information en exécutant des séquences d'instructions (programmes).

### Hardware vs. Software
| Catégorie | Description | Composants Clés |
| :--- | :--- | :--- |
| **Hardware** (Matériel) | Partie physique et composants de l'ordinateur. | Processeur (CPU), Mémoire ROM, Mémoire RAM. |
| **Software** (Logiciel) | Programmes et applications qui exploitent le matériel. | Systèmes d'exploitation, applications logicielles. |

### Types et Périphériques
* **Types de PC** : Ordinateur de bureau (*desktop*), Ordinateur portable (*laptop*), Ordinateur à carte unique (SBC - ex: Raspberry Pi).
* **Périphériques** : Sont classés en catégories : **d'entrée** (clavier, souris), **de sortie** (écran, imprimante), et **d'entrée-sortie** (disque dur, clé USB).

***

## 02. Systèmes d'exploitation

Un **Système d'Exploitation (OS)**, ou *Operating System*, est le logiciel principal qui sert d'intermédiaire entre les applications et le matériel.

### Structure et Fonctionnement
* **Noyau** (*Kernel*) : Le composant central qui gère l'exécution des programmes, la mémoire, les périphériques, les fichiers, et le réseau.
* **Interfaces** : Elles permettent l'interaction :
    * **IHM** : Interface Homme-Machine (Graphique GUI ou Ligne de commande CLI/Terminal).
    * **API** : Interface de Programmation (utilisée par les logiciels).
* **Processus** : Un programme en cours d'exécution. Les OS modernes sont **multitâches** (simulent l'exécution simultanée).

### Gestion Matérielle et Fichiers
* **Pilotes** (*Drivers*) : Programmes nécessaires pour que l'OS puisse communiquer avec un périphérique.
* **Fichiers** : L'OS gère leur création, modification, destruction, ainsi que leurs **attributs** et **permissions** (lecture, écriture, exécution).
* **Démarrage (Boot)** : Le **BIOS** initialise les composants, puis lance le système d'exploitation. L'installation se fait via un média (clé USB) créé à partir d'une **image ISO**.

***

## 03. Histoire de l'informatique

L'informatique moderne est le fruit d'une longue évolution mathématique et technologique.

| Période | Événement/Pionnier | Contribution |
| :--- | :--- | :--- |
| ~300 av. J.-C. | **Euclide** | Création de l'**algorithme d'Euclide**. |
| ~1830 | **Ada Lovelace** | Premier véritable **programme informatique**. |
| ~1936 | **Alan Turing** | Fondements scientifiques (machine de Turing). |
| 1945 | **John Von Neumann** | Architecture de von Neumann (base des PCs modernes). |
| 1947 | **Transistor** | Remplacement des tubes électroniques ; clé de la miniaturisation. |
| 1965 | **Loi de Moore** | Postule que le nombre de transistors double tous les deux ans. |
| 1969 | **Micro-processeur** | Invention du composant central (ex: Intel 4004). |
| 1975 | **Altair 8800** | Lancement de l'ère des micro-ordinateurs personnels. |

***

## 04. Composants hardware (Détails)

### 💽 Carte Mère et Stockage
* **Format** : Le format (ATX, microATX) doit correspondre au boîtier.
* **Connectique** : Comprend le **Socket** (pour le CPU), les **Slots RAM** (ex: DDR5), et les connecteurs de stockage (le **SATA** pour les disques classiques, le **M.2 NVMe** pour les SSDs performants).
* **BIOS** : Logiciel (*firmware*) sur la carte mère pour l'initialisation et la configuration.

### 🧠 Cœur du Système
* **CPU** : Défini par son **jeu d'instructions** (x86\_64, ARM), sa **cadence** (GHz) et sa **finesse de gravure** (nanomètres). Il est refroidi par un **ventirad** ou *watercooling* avec de la **pâte thermique**.
* **RAM** : Assure le stockage temporaire (*mémoire de travail*). L'utilisation en **Dual Channel** double la bande passante effective.
* **SSD** : Disque de stockage basé sur la **mémoire flash** (plus rapide et plus résistant que le HDD mécanique).

### ⚡ Alimentation et Cartes d'Extension
* **PSU** : Le bloc d'alimentation (PSU) est choisi pour sa **puissance** (Watts) et son **rendement** (certifications **80 PLUS**).
* **GPU** : La carte graphique est une extension clé, dédiée à l'affichage et aux calculs 3D, et se connecte via un slot **PCI Express 16x**.

***

## 05. Sécurité

La sécurité vise à garantir l'**Intégrité**, la **Confidentialité**, l'**Authenticité**, la **Disponibilité**, et la **Non-répudiation** d'un système et de ses données.

### Principes et Défense
* **Règles d'or** : Appliquer le **Privilège Minimum**, privilégier la **Défense en Profondeur** (sécurité en couches), et adopter le principe **Secure by Design** (penser sécurité dès la conception).
* **Menace** : Le facteur humain est la principale vulnérabilité. La sécurité absolue n'existe pas, d'où la nécessité de plans de reprise/continuité d'activité (**PRA/PCA**).
* **Bonnes Pratiques** : Utiliser un **Gestionnaire de mots de passe** pour des mots de passe longs et uniques, et activer l'**Authentification Multi-Facteurs (MFA)**.
* **Malwares** : Protéger contre les menaces comme les *ransomwares*, les *spywares* et les *chevaux de Troie*.

### Cryptographie
* **Hachage** : Fonction **unidirectionnelle** (irréversible) pour vérifier l'intégrité des données.
* **Chiffrement** : Rendu illisible (*chiffré*) mais **réversible** (*déchiffré*). Peut être **Symétrique** (une seule clé secrète) ou **Asymétrique** (paire de clés publique/privée).

### Acteurs
* **ANSSI** : Agence nationale française de la cybersécurité.
* **CNIL** : Veille au respect du **RGPD** et protège les données personnelles.
* **CERT-FR** : Équipe de réponse aux incidents de sécurité.
* **MITRE/CVE** : Organisme qui liste et référence les vulnérabilités (CVE).

***

## 06. Réseaux informatiques

Un réseau relie des **nœuds** (ordinateurs, switchs) selon une **topologie** (bus, étoile, maillée).

### Types et Documentation
* **Types de Réseaux** : Classés par portée géographique : **PAN** (personnel), **LAN** (local, ex: WiFi), **MAN** (métropolitain), **WAN** (étendu, ex: Internet).
* **Diagrammes** : Essentiels pour la documentation : **physique** (implantation réelle) et **logique** (flux d'information).
* **Protocoles** : Règles de communication (ex: TCP, IP, HTTP, SSH).

***

## 07. Bits, octets, numération

* **Bit** : 0 ou 1, unité d'information fondamentale.
* **Octet** (*Byte*) : Égal à **8 bits**.
* **Numération** : Les ordinateurs utilisent la **base binaire** (Base 2). Nous utilisons la **base décimale** (Base 10) et parfois l'**hexadécimale** (Base 16).
* **Encodage** : Convertit les caractères en binaire. **ASCII** pour les caractères de base, **Unicode/UTF-8** pour une couverture mondiale (incluant accents, émojis).

***

## 08. Adressage IP

Mécanisme d'identification sur les réseaux TCP/IP (ex: **IPv4** sur 32 bits).

### Masque de Sous-réseau
Le masque définit les limites du réseau en séparant l'adresse IP en partie **Réseau** et partie **Machine**.
* **Adresse de Réseau** : Obtenue par un **ET logique** avec le masque. Deux machines doivent avoir la même adresse de réseau pour communiquer directement.
* **Adresses Réservées** : L'adresse de **réseau** (première) et l'adresse de **broadcast** (dernière) ne sont pas attribuables à une machine.

### Calcul d'Adresse
La **Méthode du Nombre Magique** (basée sur l'octet significatif du masque) permet de déterminer rapidement la plage d'adresses IP utilisables.
