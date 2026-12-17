# Bandeja Club – Analyse du 2ᵉ trimestre 2025 avec Power BI

Projet de groupe du cours *Analyse décisionnelle avec Power BI*.
Rapport interactif destiné aux fondateurs et aux responsables de club de **Bandeja Club**, une chaîne de 6 clubs de padel (Paris, Lyon, Marseille, Toulouse, Lille, Bordeaux).

**Équipe :** NOM1, NOM2, NOM3, NOM4 · **Rendu et soutenance :** 16 décembre 2026

---

## Contexte

Les clubs louent des terrains, proposent des cours et des stages, et disposent d'une boutique et d'un bar. Les ventes se font à l'accueil, sur le site web et, depuis le 5 mai 2025, sur une application mobile.

Notre équipe data part des exports bruts des logiciels de caisse et de réservation pour livrer un rapport Power BI qui répond à sept questions de la direction sur le trimestre avril-juin 2025.

## Données

Les exports sont utilisés tels quels : **les fichiers sources ne sont jamais modifiés**, toutes les transformations sont faites dans Power Query.

| Fichier | Contenu |
|---|---|
| `Ventes_2025_04.xlsx`, `_05`, `_06` | Une ligne par vente (date, heure, club, produit, quantité, prix, canal, carte membre, date de réservation) |
| `Produits.csv` | Produits et services : nom, catégorie, coût de revient |
| `Clubs.xlsx` | Les 6 clubs : ville, type (Indoor, Outdoor, Mixte), terrains, responsable |
| `Objectifs_2025.xlsx` | Objectif de chiffre d'affaires mensuel par club |

## Préparation des données (Power Query)

- **Paramètre `Dossier_Source`** : le projet s'ouvre sur n'importe quel ordinateur.
- Trois fichiers mensuels réunis en **une seule table `Ventes`** (1 848 lignes brutes, **1 818** conservées).
- Anomalies traitées :
  - titre et ligne vide au-dessus des tableaux, colonne `Quantité` accentuée en juin ;
  - **18 doublons** supprimés (sur `ID_Vente`) ;
  - **12 quantités vides** : lignes supprimées (non reconstituables) ;
  - **9 prix vides** : reconstitués grâce au prix constant de chaque produit ;
  - canaux, codes club et codes produit harmonisés (casse, espaces, « Application » devenu « Appli ») ;
  - `Produits.csv` : séparateur `;`, virgules décimales (fr-FR), doublon du produit PAD-03 (coût de 9 € retenu) ;
  - `Objectifs` dépivoté (un mois par ligne).
- Colonnes créées : `Creneau_Horaire` (Matin avant 12 h, Après-midi de 12 h à 18 h, Soir à partir de 18 h), `Famille` et `Sous_Categorie`.
- **Fusions de contrôle** : aucune vente sans produit ni club connu.
- Les requêtes intermédiaires ne sont pas chargées dans le modèle.

## Modèle de données

Schéma en étoile :

- **Faits :** `Ventes`, `Fact_Objectifs`
- **Dimensions :** `Dates`, `Dim_Clubs`, `Dim_Produits`

Toutes les relations sont *plusieurs à un*, avec un filtre dans le sens dimension vers fait. Les deux dates de `Ventes` sont reliées à `Dates` : la **date de vente** (relation active) et la **date de réservation** (relation inactive, activée par `USERELATIONSHIP` dans une mesure).

Autres éléments : colonne calculée `Delai_Reservation` (en jours), hiérarchie de dates (année, trimestre, mois, jour), hiérarchie de produits (famille, sous-catégorie, produit), colonnes techniques masquées.

## Mesures DAX

Toutes les mesures sont rangées dans la table `_Mesures` (8 dossiers d'affichage) et formatées. Le rapport n'utilise aucune mesure implicite.

| Dossier | Mesures |
|---|---|
| Ventes | Chiffre d'affaires, nombre de ventes, quantité vendue, panier moyen |
| Marge | Marge, taux de marge, CA des produits à plus de 60 % de marge |
| Canaux et clubs | Part du CA par canal, part du CA par club |
| Membres | Ventes et panier moyen des membres et des non-membres |
| Temps | CA cumulé, CA du mois précédent, évolution (écrite avec variables) |
| Objectifs | Objectif, écart à l'objectif, taux d'atteinte |
| Réservations | CA par date de réservation, délais moyens de réservation |
| Offre | Classement des produits |

## Pages du rapport

| Page | Contenu |
|---|---|
| **Vue d'ensemble** | KPI chiffre d'affaires contre objectif, cartes, segments Mois et Club, CA par club |
| **Analyse par club** | CA contre objectif, tableau avec icônes (mise en forme conditionnelle), ligne de moyenne, petits multiples |
| **Détail club** | Page cible de l'extraction : fiche du club, CA par mois, canaux, produits |
| **Analyse de l'offre** | CA et marge par famille, Top 5 des produits, évolution par famille, hiérarchie de produits |
| **Canaux et membres** | Canaux par mois, parts, délais de réservation, membres, arbre de décomposition (analyse IA) |

**Interactivité :** segments synchronisés entre plusieurs pages, interactions entre visuels paramétrées, exploration (drill-down) des hiérarchies, extraction (drill-through) vers le détail d'un club.

**Mise en forme :** thème commun (orange, vert pétrole, doré, crème), titres explicites, valeurs écrites sur les visuels pour que l'information ne repose jamais sur la couleur seule.

## Principaux résultats (avril-juin 2025)

| Question | Résultat |
|---|---|
| Objectifs | 63 252 € pour 63 600 € : **99,45 %**. Marseille, Bordeaux et Lyon dépassent leur objectif ; Toulouse est à 86,7 % |
| Effet de l'appli | 2 720 € en mai, **7 866 € en juin** (35 % du CA de juin), surtout au détriment du site web (−44 %) |
| Familles et produits | Terrains : 44 % du CA et 75 % de marge ; **Cours : +46 %** entre avril et juin, mais 53 % de marge |
| Créneaux | Le **soir** représente 53 % du CA |
| Membres | Panier de 39,82 € contre 32,39 €, mais à canal égal l'écart disparaît : les membres achètent plus en ligne |
| Réservation | Délai moyen : 0 jour à l'accueil, 4,2 jours sur le site, 5,8 jours sur l'appli |
| Baisse marquée | **Toulouse en juin** (3 393 € → 1 910 €), surtout l'après-midi, avec quatre jours sans aucune vente |

**Recommandations :** traiter Toulouse sans attendre, accélérer l'appli en surveillant le site web, remplir les créneaux creux et développer les cours en protégeant la marge.

## Ouvrir le projet

1. Ouvrir le fichier `.pbix` avec **Power BI Desktop**.
2. Dans *Accueil → Transformer les données → Gérer les paramètres*, renseigner `Dossier_Source` avec le chemin du dossier contenant les exports, **en terminant par `\`** (exemple : `C:\Users\nom\BandejaClub_Donnees\`).
3. Cliquer sur *Fermer et appliquer*.

## Contenu du dépôt

```
├── report/     Rapport Power BI (.pbix)
├── docs/       Note à la direction, fiche qualité des données, présentation
└── README.md
```

Les exports bruts ne sont pas versionnés dans ce dépôt.

## Outils

Power BI Desktop · Power Query (langage M) · DAX

## Projet realisé par
FATOUMATA BAH, SITAN BERETE, SALIMATOU DIALLO, OLIVIA QUENUM