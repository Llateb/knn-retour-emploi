# Prédire le retour à l'emploi avec les k plus proches voisins

Projet du cours de Machine Learning, Master 1 IES-D3S, Université Paris Nanterre (décembre 2026).

## La question

Un service public de l'emploi veut renforcer l'accompagnement des demandeurs d'emploi qui ont le moins de chances de retrouver un emploi dans les 6 mois.

**À partir de 7 variables de profil et de recherche d'emploi, le k-NN peut-il prédire qui retrouvera un emploi ?**

## Les données

563 demandeurs d'emploi, 7 prédicteurs quantitatifs et une variable cible binaire (`Retour_Emploi` : Oui / Non) :

- profil : âge, années d'études ;
- recherche d'emploi : durée de chômage, candidatures sur 3 mois, score réseau, heures de formation ;
- environnement : distance au bassin d'emploi.

Jeu de données fourni dans le cadre du cours.

## La méthode

1. Exploration des données.
2. Découpage apprentissage (80 %) / test (20 %) et standardisation des variables.
3. Étude de l'effet de k : k = 1 sur-apprend (100 % en apprentissage, 83,9 % en test), k = 401 prédit toujours « Non ».
4. Choix de k par validation croisée.
5. Évaluation sur la base de test.

## Le résultat

Avec **k = 151**, le modèle classe correctement **90 %** des 112 demandeurs de la base de test, qu'il n'avait jamais vus.

## Fichiers

| Fichier | Contenu |
|---|---|
| `Rapport.pdf` | Le rapport complet de l'analyse (code, graphiques, résultats) |
| `Presentation.pptx` | La présentation du projet |
| `kNN_Retour_Emploi.Rmd` | Le code R Markdown de l'analyse |
| `01_social_emploi.csv` | Les données |


## Lancer l'analyse

Dans RStudio, ouvrir le dossier du projet (le fichier CSV doit être à côté du script), puis :

```r
install.packages(c("ggplot2", "caret", "reshape2"))
rmarkdown::render("kNN_Retour_Emploi.Rmd")
```

## L'équipe

Projet réalisé en groupe avec Imène et Marthe.
