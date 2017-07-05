# I – Outils bioinformatiques disponibles en version Spark

	## A – SparkBWA [1]

SparkBWA est un développement qui intègre l’outil Burrows-Wheeler Aligner (BWA) dans le  framework Spark Apache. BWA permet d’aligner les séquences issues d’un séquençage à haut débit sur une référence (par exemple, le génome humain). Avant d’utiliser SparkBWA, il faut créer des index propres au génome de référence avec l’outil « bwa index ». Les fichiers d’entrées de SparkBWA sont les même que BWA, soit un (single-end) ou deux (paired-end) Fastq. Le résultat est un dossier avec plusieurs BAM. Pour les regrouper, il est possible d’utiliser l’outil « samtools merge » [2] ou « Picard MergeSamFiles » [3]. A première vue, ces outils ne sont pas encore disponibles en version Spark. On peut envisager un développement pour trier et regrouper les différents BAM.
Lien de téléchargement de l’outil : https://github.com/citiususc/SparkBWA

	## B – Genome Analysis Toolkit (GATK) [4]

GATK est un outil qui permet de découvrir des variants dans les données de séquençage à haut débit. Les variants sont des changements, des variations de la séquence d’un chromosome par rapport à une référence issue de la population. GATK4 est la version alpha d’une version de l’outil utilisable sur Spark. 
Lien de téléchargement de l’outil : https://github.com/broadinstitute/gatk

# II – Pipeline de test

Le pipeline proposé dans ce projet est une suite d’outils très utilisée en bioinformatique : un aligneur puis un outil de recherche de variants (Figure 1). 




III – Métriques proposés pour l’étude

Deux types de métriques devront être pris en compte pour vérifier la pertinence de la technologie Spark dans l’optique du pipeline proposé. 





	
	


	

Figure 1. Schéma du pipeline à tester avec la technologie Spark. En ellipse, les fichiers, en rectangle les outils et en rouge les étapes non disponibles en Spark pour le moment.

	A – Métriques biologiques

Les résultats biologiques du pipeline doivent être identiques à celui issu du même processus sans utilisation de la technologie Spark. Pour cela, les variants récupérés dans les VCF par échantillons seront comparés entre les deux pipelines. 
Dans le cas où les variants attendus sont connus, on peut alors proposer deux métriques supplémentaires : la spécificité et la sensibilité. La spécificité est la probabilité de bien détecter les faux positifs, donc ne pas les retrouver dans le VCF. La sensibilité correspond à la probabilité de rapporter les vrais positifs. A notre niveau, cela représente les variants connus et attendus dans le résultat final.
Rappel de la méthode de calcul :

Sensibilité =  VP/(VP+FN)

Spécificité=  VN/(VN+FP)

	B – Métriques techniques

Au niveau des métriques techniques, les temps d’exécutions du pipeline (CPU et réel) doivent être pris en compte. L’idée est de produire des courbes en faisant varier le nombre CPU, la RAM, le nombre d’échantillons ou encore la profondeur du séquençage (30X ou 200X). Dans un second temps, un nombre de CPU/RAM idéal pourra être défini pour une exécution optimale du pipeline suivant le nombre et la taille des échantillons.

IV – Données test

Les données proposées pour les différents tests sont des données publiques du projet platinium genome [5]. 
Deux jeux de données sont à tester (tous les fastq sont téléchargeables par FTP) :
	17 patients séquencés en whole génome 30X pcr-free (sans amplification) avec réplicats techniques et trios (https://www.ebi.ac.uk/ena/data/view/PRJEB3381)
	Un trio de la même famille séquencé en whole génome 200X pcr-free (http://www.ebi.ac.uk/ena/data/view/PRJEB3246). Ce jeu de données propose des VCF de références. 

V – Références

[1] Abuín, José M. et al. “SparkBWA: Speeding Up the Alignment of High-Throughput DNA Sequencing Data.” Ed. Ruslan Kalendar. PLoS ONE 11.5 (2016): e0155461. PMC. Web. 14 June 2017.
[2] Li H.*, Handsaker B.*, Wysoker A., Fennell T., Ruan J., Homer N., Marth G., Abecasis G., Durbin R. and 1000 Genome Project Data Processing Subgroup (2009) The Sequence alignment/map (SAM) format and SAMtools. Bioinformatics, 25, 2078-9. [PMID: 19505943]
[3] http://broadinstitute.github.io/picard/index.html
[4] McKenna A, Hanna M, Banks E, Sivachenko A, Cibulskis K, Kernytsky A, Garimella K, Altshuler D, Gabriel S, Daly M, DePristo MA. The Genome Analysis Toolkit: a MapReduce framework for analyzing next-generation DNA sequencing data, 2010 GENOME RESEARCH 20:1297-303 
[5] Eberle, MA et al. (2017) A reference data set of 5.4 million phased human variants validated by genetic inheritance from sequencing a three-generation 17-member pedigree. Genome Research 27: 157-164. doi:10.1101/gr.210500.116

Bibliographie supplémentaire :
	 http://ce-publications.et.tudelft.nl/publications/1523_clusterbased_apache_spark_implementation_of_the_gatk_dna_a.pdf
	https://indico-jsc.fz-juelich.de/event/13/session/3/contribution/5/material/slides/0.pdf
