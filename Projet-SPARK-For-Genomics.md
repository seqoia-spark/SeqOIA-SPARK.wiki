
# Contexte :
L’analyse de données de séquençage de génome complet en routine dans le cadre du diagnostic clinique tend à s’imposer comme un standard au sein des établissements de santé, avec notamment le plan national France Médecine Génomique 2025 (https://www.aviesan.fr/aviesan/accueil/toute-l-actualite/plan-france-medecine-genomique-2025).
Aujourd’hui, l’analyse complète d’un génome complet de profondeur moyenne (30X) avec les méthodes et outils classiques (non parallélisés ou embarrassingly parallel) nécessite un temps d’exécution long allant de 3 jours à plusieurs semaines.
Dans le cadre de la routine clinique, il est nécessaire de diminuer ce temps d’exécution à moins de 8h afin de permettre un rendu de résultats au patient dans les temps définis par les accréditations régissant les laboratoires de biologie moléculaire.

# Objectifs :
Dans ce contexte, le Laboratoire de Recherche en Informatique de l’Université Paris Sud et la plateforme de bioinformatique de l’Assistance Publique – Hôpitaux de Paris (AP-HP) se proposent de mener une évaluation de la technologie SPARK (https://spark.apache.org/) appliquée à l’analyse de données de séquençage de génome complet.
Le but de cette étude est dans un premier temps d’évaluer les diverses solutions logicielles existantes sous SPARK pour la génomique afin de diminuer le temps d’exécution nécessaire à une analyse complète et ainsi permettre l’intégration de ces solutions logicielles aux pipelines de routine utilisés par la plateforme bioinformatique de l’AP-HP.
Actions menées par l’Université Paris Sud :
L’université Paris Sud financera une prestation de services par la société Lateral-Thoughts qui pilotera d’une part la définition de l’architecture nécessaire et d’autre part l’évaluation des outils définis. L’Université Paris Sud mettra à disposition les ressources de calcul nécessaires à cette évaluation.
Actions menées par l’AP-HP :
L’AP-HP mettra à disposition des données de séquençage de génome complet afin de conduire l’évaluation. L’AP-HP fournira aussi la liste des outils devant être évalués et s’assurera de la conformité des résultats. Enfin, si l’évaluation s’avère satisfaisante, l’AP-HP intégrera en production les outils sélectionnés.

# Résultats attendus :
Les résultats attendus sont les mesures d’intérêt pour chaque solution logicielle évaluée :
-	Architecture matérielle et logicielle nécessaire
-	Ressources nécessaires (CPU, RAM)
-	Temps humain d’exécution
-	Temps CPU d’exécution
-	Pertinence des résultats
En plus des résultats d’évaluation, la société Lateral-Thoughts formera les personnels des parties Université Paris Sud et AP-HP aux concepts et à l’utilisation de SPARK.

# Personnels Université Paris Sud :

Cécile GERMAIN (cecile.germain@lri.fr)
Christian ARNAULT (arnault@lal.in2p3.fr)
César RICHARD (cesar.richard@hds.utc.fr)

# Personnels AP-HP (Plateforme bioinformatique):

Alban LERMINE (alban.lermine@aphp.fr)
Vivien DESHAIES (vivien.deshaies@aphp.fr)
Jocelyn BRAYET (jocelyn.brayet@aphp.fr)

# Personnels AP-HP (Laboratoire de génétique moléculaire, pharmacogénétique et hormonologie):

Jérôme BOULIGAND (jerome.bouligand@aphp.fr)
Bruno FRANCOU (bruno.francou@aphp.fr)
Mélissa N’DEBI (ndebi.melissa@gmail.com)

# Personnel Lateral-Thoughts:

Olivier GIRARDOT (o.girardot@lateral-thoughts.com)
