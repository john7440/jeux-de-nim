# Jeux de Nim

Deux variantes du jeu d’allumettes en console, en Python. Dans les deux cas, le joueur qui prend la dernière allumette perd.

## Lancer le jeu

Python 3 suffit. Depuis la racine du dépôt :

```bash
python nim_games.py
```

| Choix | Variante | Adversaire |
| --- | --- | --- |
| `s` | Standard | Un autre joueur |
| `b` | Standard | L’ordinateur |
| `m` | Marienbad | Un autre joueur |
| `mb` | Marienbad | L’ordinateur |

## Règles

- **Standard** : une pile de 21 allumettes. Prenez de 1 à 4 allumettes à chaque tour, sans dépasser le nombre restant. Le bot utilise le reste modulo 5 au premier coup et cherche ensuite à compléter le coup précédent à 5. Il n’est pas garanti de gagner.
- **Marienbad** : quatre piles de 1, 3, 5 et 7 allumettes. Choisissez une seule pile non vide et retirez autant d’allumettes que vous voulez dans cette pile. Le bot choisit sa pile et sa quantité au hasard.

Le menu demande qui commence, puis affiche les coups et les allumettes restantes. Les règles et les modes se trouvent dans [`nim_games.py`](nim_games.py).

## Limite

En mode standard, la saisie contrôle la plage de 1 à 4 mais ne refuse pas un choix supérieur au nombre d’allumettes restantes.
