# Caracs principales d'un métier
* la valeur bonus de statut social qu'il fournit
* proba de l'avoir à la majorité
* Une carac associée appelée GradeProfession peut avoir des effets selon le métier (impliquant essentiellement une promotion à une profession supérieure)

# Classes laborieuses

### Cultivateur de champignons
statut social : 0
Si statut social < guerrier des clans
Proba 0.25

### Bâtisseur de taudis
statut social : 0
Si statut social < guerrier des clans
Proba 0.15

### Mineur
statut social : 0
Si statut social < guerrier des clans
Proba 0.25

### Gardien de nourissons
statut social : 5
Proba 0.005
http://bibliotheque-imperiale.com/index.php/Femelle_Skaven
Castré

### Récolteur de nourriture des marais
statut social : 0
Si statut social < guerrier des clans
Proba 0.05
Si Lieu::Skarogne Proba +0.1
https://bibliotheque-imperiale.com/index.php/Skarogne


### Docker
statut social : 0
Si statut social < guerrier des clans
Proba 0.05

### Servant de machine Skyre
statut social : 40
* Si statut social < guerrier des clans
* Proba 0.02
* Détermination de la [machine](machine) au hasard
* Proba de contamination à la malepierre +0.04 par mois

### Garde d'esclave
statut social : 60
Proba 0.008
Tirer au hasard quels esclaves à surveiller parmi les métiers d'esclaves. 

### Entreteneur de galerie
statut social : 0
Si statut social < guerrier des clans
Proba 0.1

# Intrigues 

### Espion chez les autres clans skavens
statut social : 100
Proba 1 sur 2000

### Espion dans le monde de la surface
statut social : 120
Proba 1 sur 5000
+ 0.03 si Eschin
À priori chez les humains qui sont les seuls vraiment facilement infiltrables et corruptibles

# économie

### Préparateur de drogues
statut social : 90
Proba 1 sur 5000
Breuvage skaven, Skalm
A base de malepierre ou pas

### Ingénieur
statut social : 180
Risques de mutations + 0.05 (travail sur de la malepierre)
Peut se créer des objets et des armes personnelles ?

### Observateur et chasseur de malepierre
statut social : 90
Travaille dans un observatoire en surface pour repérer les météorites de malepierre qui chutent sur terre et aller les chercher. (taille approximative = un poing humain)
Proba de voir une chute 0.01 par mois

### Médecin
statut social 240
Proba 0.001
Si Moulder proba +0.01
* montée de niveau possible vers les médecins personnels des grands seigneurs => double le statut

### Raffineur de malepierre
statut social : 200
petit sorcier
risque de maladies
Rapports avec tous les gros utilisateurs (magiciens, assassins, ingénieurs, prêtres de la peste)

# Guerriers

### Coureur d’égouts
statut social : 90
Condition : clan eshin
Proba 0.4

### Assassin
statut social : 200
Condition : fourrure noire, clan Eshin, entrainement long
Proba : 1 sur 100 ( pas dès l'affectation de métier)

### Vermine de choc
statut social : 110
Condition : fourrure noire
Proba 1 sur 2

### Guerrier des clans
statut social : 80
Si statut social suffisant et pas d'autre métier
Sinon proba 0.12

### Moine de la peste
statut social : 90
Si confrérie de la peste
Proba 0.02

### Prêtre de la peste
statut social : 180
Si confrérie de la peste
Proba 0.002

### Maître corrupteur
statut social : 250
Si clan Moulder
Proba 0.01

### Chef de meute
statut social : 140
Si clan Moulder
Proba 0.09

# Magiciens et seigneurs

### Technomage
statut social : 240
Si fourrure blanche
* Proba 0.0 + 0.01 si Skyre
* [événements de carrière](Technomage)

### Prophète gris
statut social : 600
Si cornes et pelage gris
Proba 0.95