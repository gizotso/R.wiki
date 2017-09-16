source("Mybirds.R")

Si l’utilisateur veut que ses fonctions soient chargées au démarrage de R, il peut les enregistrer dans un workspace .RData qui sera chargé en mémoire s’il est localisé dans le répertoire de travail de démarrage.
Une autre possibilité est de configurer le fichier ‘.Rprofile’ ou ‘Rprofile’ (voir ?Startup pour les
détails). Enfin, il est possible de créer un package mais ceci ne sera pas abord´e ici (on se reportera
au manuel “Writing R Extensions”)

# Running R from the Cmd line (Cmd/bash)

http://stackoverflow.com/questions/18306362/run-r-script-from-command-line
Rscript a.R

# Source all R files from one folder dynamically
- http://stackoverflow.com/questions/10291520/reading-all-scripts-and-data-files-from-multiple-folders
- http://stackoverflow.com/questions/26045478/source-r-scripts-in-different-folders
-  http://adv-r.had.co.nz/Data-structures.html
