# Types de fichiers

- Source .ml
- Interface .mli
- Bytecode (compilé) .cmo
- Bytecode d'interface (compilé) .cmi

# Compilation

Compiler les fichiers .mli puis les .ml correspondants : `ocamlc -c fichier.mli` `ocamlc -c fichier.ml`. Cela produit un fichier .cmi et .cmo.
On peut aussi faire les deux en une fois commande : `ocamlc -c fichier.mli fichier.ml`

Il faut ensuite relier les fichier compilés de la façon suivante : `ocamlc graphics.cma f1.cmo f2.cmo f3.cmo -o exe1` où 

- graphics.cma est une bibliothèque, plusieurs peuvent être ajoutés à cet endroit
- f1 à f3 sont des fichiers compilés
- exe1 est le nom de l'exécutable généré

Ces opérations génèrent un fichier exécutable.

# Dans le code

Rien de particulier à faire à part une bonne gestion des modules.
Utiliser `Open nom_du_module` pour se mettre dans le contexte d'un module. Cela permet de taper par exemple `color` au lieu de `Graphics.color`. Il ne faut pas en abuser pour éviter les conflits de d'identifiants.