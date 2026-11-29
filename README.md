# Analyse des parties d'un jeu vidéo en équipe (Tableau)

Projet réalisé en 2024 : visualiser ce qui influence l'issue d'une manche dans un jeu en équipe (niveau des joueurs, carte jouée, durée des manches), à partir d'une base anonymisée de joueurs.

## Données

`PlayerRoundsData.xlsx` : 2 000 manches, 8 colonnes.

| Colonne | Contenu |
|---|---|
| `PlayerId` | Identifiant du joueur (vide : données anonymisées) |
| `MatchId` | Identifiant de la partie |
| `RoundNumber` | Numéro de la manche |
| `PlayerTeam` | Équipe du joueur |
| `RoundTimeInSeconds` | Durée de la manche |
| `MapName` | Carte jouée |
| `PlayerSkill` | Niveau du joueur |
| `RoundOutcome` | Issue de la manche (victoire, défaite, abandon…) |

## Questions traitées

1. Le niveau des joueurs influence-t-il l'issue de la manche ?
2. Quelle est la durée moyenne des manches selon la carte ?
3. Comment se répartissent victoires et défaites par équipe ?
4. Les résultats varient-ils selon la carte ?
5. Quelle est la carte la plus jouée ?

## Résultats

Chaque ligne correspond à un joueur dans une manche (135 parties au total).

### 1. Le niveau des joueurs pèse sur l'issue de la manche, surtout chez les meilleurs

| Niveau du joueur (quartiles) | Taux de victoire |
|---|---|
| 827 à 1 304 | 45,9 % |
| 1 304 à 1 608 | 46,0 % |
| 1 608 à 1 912 | 52,1 % |
| 1 912 à 3 198 | **64,4 %** |

Le niveau médian est de 1 700 pour les victoires, contre 1 520 pour les défaites. L'effet n'apparaît qu'au-dessus de la médiane et devient fort dans le dernier quart. Les 85 lignes au niveau égal à 0, probablement des valeurs manquantes, sont exclues de ce calcul.

### 2. La durée des manches varie presque du simple au double selon la carte

De 145 s en moyenne sur Wild Valley à 274 s sur R&D Center. PMC Camp (255 s) et Deserted Harbor (221 s) sont aussi parmi les plus longues.

### 3. L'équipe 0 est nettement avantagée

Elle gagne 56,9 % de ses manches, contre 46,0 % pour l'équipe 1. Les données ne précisent pas ce que représentent les deux équipes (attaque et défense, par exemple).

### 4. La carte n'influence pas le résultat

Le taux de victoire va de 49,5 % (Deserted Harbor) à 53,9 % (Wild Valley). Un écart de 4 points sur des groupes de 104 à 369 lignes relève du hasard.

### 5. Maori Shrine est la carte la plus jouée

369 lignes sur 2 000 (18 %), devant Deserted Harbor (291) et Skell Tech Port (276). Construction Site est la moins jouée (104).

## Limites

- Aucune information sur ce que représentent les équipes 0 et 1, ni sur la façon dont le niveau est calculé.
- 85 lignes ont un niveau égal à 0 : elles sont traitées comme des valeurs manquantes.
- Les manches nulles (23) et les abandons (25) sont trop peu nombreux pour être analysés à part.

## Stack

Tableau Desktop

## Ouvrir le projet

Ouvrir `VISUALISATION D'UNE BASE DE DONNEES DE JOUEURS.twbx` avec Tableau Desktop ou Tableau Reader : les données sont incluses dans le classeur.
