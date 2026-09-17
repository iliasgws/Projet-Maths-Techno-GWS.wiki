# Projet Maths-Techno : documentation

Application de bureau pour saisir des notes, calculer les moyennes et les enregistrer dans un fichier Excel.

## Le principe

L'application se place entre l'utilisateur et le fichier Excel. On ne touche jamais au fichier directement : on passe par le formulaire, le programme vérifie chaque donnée, puis il écrit dans Excel. C'est le fichier Excel qui reste la seule source de données, donc rien n'est perdu quand on ferme l'application.

## Le fichier de données

Au premier lancement, le programme crée `data/notes.xlsx` à côté de `main.py`. Une seule feuille, `Notes`, avec ces colonnes :

| Colonne | Contenu |
| --- | --- |
| ID | numéro unique, attribué automatiquement |
| Nom | nom complet de l'élève |
| Classe | classe et lettre, par exemple `TCS-B` |
| Mathématiques | note sur 20 |
| Sciences | note sur 20 |
| Histoire | note sur 20 |
| Moyenne | moyenne des trois notes, arrondie à deux décimales |

La moyenne est calculée ainsi : `(mathématiques + sciences + histoire) / 3`.

## L'interface

La fenêtre a deux zones.

Le formulaire en haut :
- `Nom` : champ texte libre ;
- `Classe` : liste déroulante (CE6, 1AC, 2AC, 3AC, TCS, 1BAC, 2BAC) ;
- `Lettre` : liste déroulante (A, B, C) ;
- trois champs de notes, un par matière ;
- quatre boutons : `Ajouter`, `Modifier`, `Supprimer`, `Vider`.

Le tableau en bas affiche tout le contenu du fichier Excel. Quand on clique sur une ligne, ses données se recopient dans le formulaire pour pouvoir les modifier ou supprimer l'élève.

## Les vérifications

Avant chaque enregistrement, le programme contrôle :

- le nom n'est pas vide ;
- une classe et une lettre sont choisies ;
- les trois notes sont remplies et comprises entre 0 et 20 ;
- les notes décimales avec virgule fonctionnent, par exemple `12,5` ;
- l'élève n'existe pas déjà dans la même classe (la combinaison `Nom + Classe` doit être unique).

Si une donnée est fausse, un message indique le champ à corriger et rien n'est enregistré.

## Ce qui se passe à chaque action

**Ajouter** : le formulaire est vérifié, la moyenne est calculée, la ligne est écrite dans Excel avec un nouvel ID (le plus grand ID existant plus un), puis le tableau est rechargé depuis le fichier.

**Modifier** : pareil, mais la ligne portant l'ID sélectionné est remplacée au lieu d'être ajoutée.

**Supprimer** : une confirmation est demandée, puis la ligne est retirée du fichier.

**Vider** : le formulaire est effacé, rien n'est enregistré.

Dans tous les cas, l'écran n'est mis à jour qu'après une sauvegarde réussie dans Excel. Si le fichier est ouvert dans Excel et verrouillé, un message le signale et l'application reste ouverte.

## Les technologies

- Python 3.10 ou plus récent
- Tkinter pour la fenêtre, `ttk.Treeview` pour le tableau
- openpyxl pour lire et écrire le fichier Excel

## Lancer l'application

```bash
git clone https://github.com/iliasgws/Projet-Maths-Techno-GWS.git
cd Projet-Maths-Techno-GWS
python -m pip install -r requirements.txt
python main.py
```

Sur Linux, il faut parfois installer Tkinter séparément : `sudo pacman -S tk` (Arch) ou `sudo apt install python3-tk` (Debian/Ubuntu).

## Tests

Chaque push sur `main` ou `dev` déclenche une vérification automatique sur GitHub Actions : contrôle de syntaxe et test de la logique (ajout, modification, suppression, validation des notes, calcul des moyennes) sans interface graphique.
