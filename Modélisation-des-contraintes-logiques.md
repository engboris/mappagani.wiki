Le but est de construire une fonction qui transforme une matrice en un ensemble de contraintes logiques représentée par une formule sous forme normale conjonctive. On a donc une fonction `(matrice d'adjacence -> CNF)`.

On note φ{i,j,c} pour "La région de germe (i, j) dans la matrice d'adjacence est coloriée avec la couleur c".
L'ensemble de nos 4 couleurs est {c<sub>0</sub>, c<sub>1</sub>, c<sub>2</sub>, c<sub>3</sub>}.

Les contraintes sont les suivantes : 
- Existence : la région a au moins une couleur
- Unicité : la région n'a qu'une seule couleur
- Adjacence : les régions voisines n'ont pas la même couleur

On modélise chaque propriétés par une formule à mettre en CNF :
- Existence : chaque case (i,j) représente une clause (φ<sub>{i,j,c<sub>0</sub>}</sub> \/ φ<sub>{i,j,c<sub>1</sub>}</sub> \/ φ<sub>{i,j,c<sub>2</sub>}</sub> \/ φ<sub>{i,j,c<sub>3</sub>}</sub>)
- Unicité : Soit ψ<sub>c<sub>0</sub></sub> = (φ<sub>{i,j,c<sub>0</sub>}</sub> => (¬φ<sub>{i,j,c<sub>1</sub>}</sub> /\ ¬φ<sub>{i,j,c<sub>2</sub>}</sub> /\ ¬φ<sub>{i,j,c<sub>3</sub>}</sub>)). ψ<sub>c</sub> prend la couleur c à gauche de l'implication et les autres couleurs à droite. La contrainte d'unicité est représentée par la formule (ψ<sub>c<sub>0</sub></sub> /\ ψ<sub>c<sub>1</sub></sub> /\ ψ<sub>c<sub>2</sub></sub> /\ ψ<sub>c<sub>3</sub></sub>).
- Adjacence : TODO