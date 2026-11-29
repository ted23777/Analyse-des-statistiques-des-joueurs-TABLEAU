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

## Stack

Tableau Desktop

## Ouvrir le projet

Ouvrir `VISUALISATION D'UNE BASE DE DONNEES DE JOUEURS.twbx` avec Tableau Desktop ou Tableau Reader : les données sont incluses dans le classeur.
