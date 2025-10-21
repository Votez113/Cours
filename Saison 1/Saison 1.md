# 📚 Résumé des Cours d'Informatique

Ce document est un condensé des notions clés couvertes dans les différents modules de formation.

---

## 01. Comment fonctionne un ordinateur ?

[cite_start]Un **ordinateur** (*computer*) est un système programmable qui traite l'information en exécutant des instructions[cite: 2453].

### Types d'Ordinateurs Personnels (PC)
* [cite_start]**Ordinateur de bureau** (*desktop*) : Destiné à un usage fixe, composé d'une unité centrale, d'un écran et de périphériques[cite: 2472, 2474].
* [cite_start]**Ordinateur portable** (*laptop*) : Facilement transportable, incluant tablettes et ultrabooks[cite: 2483, 2491, 2493].
* [cite_start]**Ordinateur à carte unique** (SBC) : Construit sur un seul circuit imprimé, souvent pour l'informatique embarquée[cite: 2497, 2499].

### Composants & Périphériques (Hardware & Software)
| Catégorie | Description | Exemples |
| :--- | :--- | :--- |
| **Hardware** | [cite_start]Composants physiques[cite: 2556]. | [cite_start]Processeur (CPU), Mémoire ROM, Mémoire RAM[cite: 2561, 2562, 2563]. |
| **Software** | [cite_start]Programmes et système d'exploitation[cite: 2557]. | [cite_start]Windows, MacOS, GNU/Linux[cite: 1778, 1779, 1780]. |
| **Périphériques d'entrée** | Transmettent l'info. [cite_start]à l'ordinateur[cite: 2571]. | [cite_start]Clavier, souris, microphone, webcam[cite: 2577, 2579, 2582]. |
| **Périphériques de sortie** | [cite_start]Font sortir l'info. de l'ordinateur[cite: 2572]. | [cite_start]Écran, imprimante, haut-parleurs[cite: 2587, 2588, 2589]. |
| **Périphériques E/S** | [cite_start]Effectuent les deux[cite: 2573]. | [cite_start]Disque dur, clé USB, modem[cite: 2593, 2594]. |

---

## 02. Systèmes d'exploitation

[cite_start]Un **Système d'Exploitation (OS)** est le logiciel principal, agissant comme intermédiaire entre les applications et le matériel[cite: 1764, 1765].

### Structure de l'OS
* [cite_start]**Noyau** (*Kernel*) : Composant principal gérant l'exécution, les ressources, les périphériques et le réseau[cite: 1795, 1797, 1800].
* **Interfaces** :
    * [cite_start]**IHM** (Graphique ou Ligne de commande) : Interaction avec l'humain[cite: 1811].
    * [cite_start]**API** : Interaction avec les programmes[cite: 1844].
* [cite_start]**Processus** : Programme en cours d'exécution ; un OS est généralement **multitâches**[cite: 1863, 1870].

### Gestion du Matériel
* [cite_start]**Pilotes** (*Drivers*) : Programmes permettant à l'OS d'interagir avec les périphériques[cite: 1880]. [cite_start]Les périphériques **"Plug-and-play"** sont automatiquement configurés par l'OS[cite: 1892, 1893].

### Installation
[cite_start]Pour installer un OS, on utilise un **média d'installation** (clé USB) créé à partir d'une **image ISO**[cite: 1970, 1974]. [cite_start]Il faut modifier l'ordre de démarrage dans le **BIOS** pour *booter* sur ce média[cite: 1980].

---

## 03. Histoire de l'informatique

L'informatique moderne repose sur des siècles de travaux :
* [cite_start]**Racines Antiques** : **Euclide** (algorithme, ~300 av. J.-C.) [cite: 1221, 1222][cite_start], **Al-Khwarizmî** (origine des mots *algorithme* et *algèbre*, ~800-850)[cite: 1111, 1112].
* [cite_start]**Pionniers** : **Ada Lovelace** (premier programme, ~1830) [cite: 95] [cite_start]et **Alan Turing** (machine de Turing, fondements théoriques, ~1936)[cite: 130].
* **Révolution du XXe** :
    * [cite_start]**Architecture de Von Neumann** (1945)[cite: 168].
    * [cite_start]Invention du **Transistor** (1947), clé de la miniaturisation[cite: 189, 198].
    * [cite_start]Invention du **Circuit Intégré** (1958)[cite: 213].
    * [cite_start]**Loi de Moore** (1965) : le nombre de transistors double tous les deux ans[cite: 254].
    * [cite_start]Invention du **Microprocesseur** (Intel 4004, 1969)[cite: 228, 232].

---

## 04. Composants hardware

### 💽 Carte Mère
Elle relie les composants. [cite_start]Les formats courants sont **ATX** et **microATX**[cite: 1335].
* [cite_start]**Socket** : Connecteur pour le **Processeur** (CPU)[cite: 980].
* [cite_start]**Slots mémoire** : Pour les barrettes **RAM** (DDR4, DDR5, etc.)[cite: 1032, 1461].
* **Connecteurs stockage** : **SATA** (le plus fréquent) ; [cite_start]**M.2 NVMe** pour les SSDs ultra-rapides[cite: 1103, 1105].
* [cite_start]**Slots d'extension** : Principalement **PCI Express** (PCIe) pour la **Carte Graphique** (GPU)[cite: 1076, 1636].

### 🧠 Composants Clés
* [cite_start]**Processeur (CPU)** : Caractérisé par son **jeu d'instructions** (ex: AMD64), sa **finesse de gravure** (nanomètres) et sa **cadence** (GHz)[cite: 1353, 1368, 1375]. [cite_start]Nécessite un **ventirad** et de la **pâte thermique** pour le refroidissement[cite: 1414, 1428].
* [cite_start]**Mémoire Vive (RAM)** : Stocke les données de travail (Go, MHz)[cite: 1443, 1451, 1452]. [cite_start]L'utilisation en **Dual Channel** double la bande passante[cite: 1477].
* [cite_start]**Disque SSD** (*Solid State Drive*) : Utilise de la mémoire **flash**[cite: 1537, 1538]. [cite_start]Plus performant et résistant que le Disque Dur (HDD)[cite: 1539, 1540].

### 🔌 Alimentation (PSU)
[cite_start]Convertit le 220V en basses tensions continues (12V, 5V, 3.3V)[cite: 1677].
* [cite_start]Le critère principal est la **puissance délivrée** (Watts)[cite: 1681].
* [cite_start]La **Certification 80 PLUS** garantit un certain **rendement** (ex: Gold, Platinum)[cite: 1696, 1710].

---

## 05. Sécurité

[cite_start]La sécurité doit être assurée par tous, en respectant des principes stricts[cite: 2604, 2611].

### Principes Fondamentaux
* [cite_start]**Menace #1** : L'utilisateur (malveillant ou maladroit)[cite: 2696, 2697].
* [cite_start]**Défense en Profondeur** : Sécurité organisée en plusieurs couches indépendantes[cite: 2706].
* [cite_start]**Principe du Moindre Privilège** : Accorder uniquement les accès strictement nécessaires[cite: 2700].
* [cite_start]**Sécurité par Conception** (*Secure by design*) : Penser à la sécurité dès le début de la conception d'un projet[cite: 2724, 2725].

### Outils & Bonnes Pratiques
* [cite_start]**Mots de Passe** : Doivent être longs, aléatoires et **uniques**[cite: 2808]. [cite_start]Stockage sécurisé via un **gestionnaire de mots de passe**[cite: 2813].
* [cite_start]**Authentification Multi-Facteurs (MFA/2FA)** : Utilisation d'au moins deux facteurs différents (connaissance, possession, biologique)[cite: 2834, 2835].
* [cite_start]**Antivirus/Antimalware** : Fonctionne par **analyse de signature** ou **analyse comportementale** (heuristique)[cite: 2846, 2847].
    * [cite_start]*Malwares* : *Ransomware* (chiffre les données contre rançon) [cite: 2851][cite_start], *Spyware* (espionne) [cite: 2852][cite_start], *Rootkit* (furtif)[cite: 2857].

### Cryptographie
* [cite_start]**Hachage** : Fonction **unidirectionnelle** (irréversible) pour garantir l'**intégrité**[cite: 2872].
* [cite_start]**Chiffrement Symétrique** : Même clé pour chiffrer et déchiffrer[cite: 2878].
* [cite_start]**Chiffrement Asymétrique** : Paire de clés (publique/privée) pour sécuriser l'échange[cite: 2886].

---

## 06. Réseaux informatiques - Introduction

[cite_start]Un réseau est constitué de **nœuds** et de **liens** connectés selon une **topologie**[cite: 2915, 2943].

### Topologies
* [cite_start]En **Bus**, en **Anneau**, en **Étoile**, **Maillée**[cite: 2944, 2945, 2946]. [cite_start]La topologie en étoile est la plus courante pour les réseaux locaux (LAN)[cite: 2955].

### Diagrammes Réseau
[cite_start]Outils essentiels pour la documentation et la maintenance[cite: 2974, 2976].
1.  [cite_start]**Diagramme Physique** : Montre l'organisation réelle des équipements[cite: 2986].
2.  [cite_start]**Diagramme Logique** : Montre comment les informations traversent le réseau (IP, VLAN, etc.)[cite: 2988].

---

## 07. Bits, octets, numération

* [cite_start]**Bit** : Unité de base (0 ou 1)[cite: 1993].
* [cite_start]**Octet** (*Byte* en anglais) : Groupe de **8 bits**[cite: 1998, 1999].
* [cite_start]**Multiples** : Confusion entre le **Système International (Base 10)** (kilo = 1000) et les **Préfixes Binaires (Base 2)** (kibi = 1024)[cite: 2007, 2013, 2016].
* **Numération** :
    * [cite_start]**Binaire (Base 2)** : 0, 1, 10, 11...[cite: 2145, 2147].
    * [cite_start]**Décimal (Base 10)** : 0 à 9[cite: 2129].
    * [cite_start]**Hexadécimal (Base 16)** : 0 à 9, puis A à F[cite: 2138, 2140].
* [cite_start]**Encodage** : **ASCII** (128 caractères) ou **Unicode/UTF-8** (supporte toutes les écritures du monde)[cite: 2164, 2438, 2442].

---

## 08. Adressage IP

Le protocole de communication de base pour l'interconnexion.

### Adressage IPv4
* [cite_start]Composée de **4 octets/32 bits** (nombres de 0 à 255)[cite: 587, 600].
* [cite_start]Sépare l'adresse en partie **réseau** et partie **machine** via le **Masque de Sous-réseau**[cite: 616, 617].

### Rôles du Masque
* [cite_start]Deux machines doivent avoir la **même adresse de réseau** (calculée par un **ET logique** entre l'IP et le masque) pour communiquer directement[cite: 647, 648, 687, 695].
* [cite_start]Le nombre de zéros dans le masque binaire ($2^n$) détermine le nombre total d'adresses dans le réseau[cite: 705, 715].
* [cite_start]**Adresses Réservées** : L'adresse de **réseau** (première de la plage) et l'adresse de **broadcast** (dernière)[cite: 718, 719, 720].

---

## Conclusion : Bilan et Futures Saisons

[cite_start]La Saison 1 a posé les bases (hardware, réseau, sécurité, calcul)[cite: 19, 27].
* [cite_start]**Saison 2** : Axée sur l'**Assistance Utilisateur** (Linux, gestion de parc, résolution d'incidents, ITIL)[cite: 36, 39, 41, 44].
* [cite_start]**Saison 3** : Approfondissement des notions de **Réseau**[cite: 52, 53].

---