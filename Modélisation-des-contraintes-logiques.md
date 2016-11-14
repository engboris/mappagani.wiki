Le but est de construire une fonction qui transforme une matrice en un ensemble de contraintes logiques représentée par une formule sous forme normale conjonctive. On a donc une fonction `(matrice d'adjacence -> CNF)`.

On note φ{i,j,c} pour "La région de germe (i, j) dans la matrice d'adjacence est coloriée avec la couleur c".

Les contraintes sont les suivantes : 
- Existence : la région a au moins une couleur
- Unicité : la région n'a qu'une seule couleur
- Adjacence : les régions voisines n'ont pas la même couleur

On modélise chaque propriétés par une formule à mettre en CNF :
- Existence : chaque case (i,j) représente une clause (φ{i,j,c0} \/ φ{i,j,c1} \/ φ{i,j,c2} \/ φ{i,j,c3})
- Unicité : chaque case (i,j) représente une formule (φ{i,j,c0} ⊕ φ{i,j,c1} ⊕ φ{i,j,c2} ⊕ φ{i,j,c3})
- Adjacence : chaque (i,j) représente une formule φ{i,j,c0} => (¬φ{i,j,c1} /\ ¬φ{i,j,c2} /\ ¬φ{i,j,c3}) pour toute couleur c à la place de c0
