# Lab 1 : Installation, lancement et premier script Python

Premiers pas avec Python : lancer un script depuis le terminal, lire une saisie et afficher un résultat.

## Fichiers

| Fichier | Rôle |
|---|---|
| `bonjour.py` | Affiche `Bonjour Python` |
| `bonjour_input.py` | Demande un prénom, salue l'utilisateur et compte les caractères |

## Lancer

Python 3.6 ou plus récent est nécessaire.

```bash
python bonjour.py
python bonjour_input.py
```

Sous macOS / Linux, remplacer `python` par `python3`.

## Exemple

```text
Quel est votre prénom ? Akram
Bonjour Akram
Ravi de te rencontrer, Akram !
Longueur du prénom : 5 caractères.
```

## Notions utilisées

- `input()` renvoie toujours une chaîne (`str`).
- `strip()` retire les espaces au début et à la fin de la saisie.
- L'affichage est fait de deux façons : par concaténation (`"Bonjour " + prenom`) et par f-string.
- `len()` compte les caractères.
