# Diagnostic_de_performance_-nerg-tique_ENEDIS
Analyse des Diagnostics de Performance Énergétique (DPE) du département du Rhône sous Power BI.
Analyse des Diagnostics de Performance Énergétique- Département du Rhône (69) 

📋 Contexte du projet 

Ce projet a été réalisé dans le cadre du défi Open Data University & Enedis.  L'objectif initial était de comprendre les dynamiques de consommation et évaluer les gains potentiels d'une rénovation énergétique. 

🎯 Objectifs et Problématique 

Face à la complexité de l'obtention des données de consommation réelles (Enedis), l'analyse a été adaptée pour se concentrer sur les déterminants de la performance énergétique.  La problématique finale est : Quels sont les facteurs qui influencent la performance énergétique des logements du Rhône, et quels sont les gains potentiels d'une rénovation ? 

📊 Sources de données 

    Données principales : Diagnostics de Performance Énergétique (DPE) pour les logements existants, fournies par l'ADEME (Agence de la transition écologique). 

    Périmètre géographique : Département du Rhône (69). 

    Taille de l'échantillon :  45k  DPE établies 

🛠️ Outils et Technologies 

    Power BI Desktop : Modélisation des données, création des mesures DAX et conception des tableaux de bord interactifs. 

    Power Query : Nettoyage, transformation et structuration des données (modèle en étoile). 

    Canva : Création de la maquette de présentation et du storytelling visuel. 

🏗️ Structure du Modèle de Données (Modèle en Étoile) 

Pour optimiser les performances et la clarté, les données ont été organisées selon un modèle en étoile : 

    Table de Faits (fait) : Contient les mesures quantitatives (coûts, consommations, émissions de GES) et les clés étrangères. 

    Tables de Dimensions : 

    dim_annee_construction : Permet l'analyse de la performance selon l'âge du bâti. 

    dim_date : Table de calendrier pour les analyses temporelles (dates des DPE). 

    dim_energie : Typologie des énergies principales de chauffage. 

    dim_etiquette_dpe : Classes DPE (A à G) avec leur ordre de tri spécifique. 

    dim_etiquette_ges : Classes GES (A à G) avec leur ordre de tri spécifique. 

    dim_localisation : Informations géographiques (communes, codes postaux, coordonnées GPS). 

    dim_type_batiment : Caractéristiques du bâti (maison, appartement, immeuble). 

📈 Contenu du Tableau de Bord (4 pages) 

    Le Tableau de Bord Global : Vue d'ensemble du parc immobilier (KPIs, répartition des étiquettes DPE, répartition par énergie de chauffage). 

    Les Clés de la Performance Énergétique : Analyse des déterminants (impact du type d'énergie sur le coût et la classe DPE, profil des logements par étiquette). 

    Répartition dans la Région : Cartographie interactive permettant d'explorer les coûts moyens par commune du Rhône. L'utilisateur peut filtrer par commune et par étiquette DPE (grâce à des boutons interactifs) pour visualiser la répartition spatiale des logements énergivores à l'échelle du quartier. 

    Les Gains Potentiels : Simulateur interactif estimant les économies réalisables (en € et en kWh) en passant d'une classe énergétique à une autre (ex: de C à A), avec un détail des gains par usage (chauffage, eau chaude, etc.). 

⚠️ Limites de l'étude 

    Absence de données réelles : L'analyse se base sur les coûts et consommations théoriques estimés par le DPE. 

    Biais d'échantillonnage : L'échantillon extrait présente une surreprésentation des logements récents (classes A, B, C). Les passoires thermiques (E, F, G) sont sous-représentées, limitant l'analyse approfondie de l'impact de l'année de construction. 

    Hypothèses de calcul : Les économies estimées ne prennent pas en compte les comportements individuels des occupants ni les variations réelles des prix de l'énergie. 

🚀 Comment utiliser ce projet 

    Télécharger le fichier .pbix (le rapport Power BI). 

    Ouvrir le fichier avec Power BI Desktop. 

    Les données sources (CSV extraites de l'ADEME) sont incluses dans le dossier /data pour permettre le rafraîchissement du rapport. 

👤 Auteur 

    KIANIMEHR Sarina • SYLVIE Marie • TABANGOLI Josiane 

    Projet réalisé en décembre 2026 – IUT LYON LUMIÈRE  II 
