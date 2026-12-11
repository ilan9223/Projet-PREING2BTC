CY-Antibio-Tech

Ce programme lit un fichier CSV de laboratoire (souris avec antibiotique ou placebo) et crée 3 fichiers CSV et 3 graphiques.

Comment utiliser le programme :
1. Installer matplotlib avec la commande pip install matplotlib
2. Dans le dossier du projet, mettre le code et créer un dossier input.
3. Mettre le fichier CSV à analyser dans le dossier input (un seul fichier CSV).
4. Lancer le code depuis le dossier du projet.
5. Récupérer les résultats dans les dossiers créés automatiquement : le dossier output contient fecal_data.csv, caecum_data.csv et ileum_data.csv, et le dossier images contient fecal_plot.png, caecum_boxplot.png et ileum_boxplot.png.

Si le programme affiche "Put exactly one CSV file in this folder", le dossier input est vide, mal placé, ou contient plusieurs fichiers CSV.

Limitations :
- Il faut un seul fichier CSV dans le dossier input.
- Les noms de sites colon, caecum et ileum sont écrits dans le programme.
- Les diagrammes en boîte utilisent seulement les souris de 21 jours.
- Seuls 2 groupes sont gérés : antibiotique (rouge) et placebo (bleu).
- Une valeur vide, ou égale à 0, dans le CSV arrête le programme avec une erreur.
- Le graphique fécal montre la zone minimum-maximum et la moyenne, mais pas une courbe par souris.
- Les graphiques sont en log10, mais les fichiers CSV de sortie contiennent les valeur brutes.
- La colonne frequency_live_bacteria n'est pas utilisée.
