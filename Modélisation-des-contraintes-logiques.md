Le but est de construire une fonction qui à partir d'une liste de seeds/germes et de la liste d'adjacence correspondante produit un ensemble de contraintes logiques représentée par une formule sous forme normale conjonctive. On a donc une fonction `(liste seeds -> matrice d'adjacence -> CNF)`.

**Données** : 
- S = {s<sub>0</sub>, s<sub>1</sub>, ..., s<sub>n</sub>} la liste de seeds
- M la matrice d'adjacence
- voisins(s<sub>i</sub>) = {v<sub>0</sub>, v<sub>1</sub>, ..., v<sub>n</sub>} la fonction qui renvoie les voisins d'un germe s<sub>i</sub>
- L'ensemble des 4 couleurs est {c<sub>0</sub>, c<sub>1</sub>, c<sub>2</sub>, c<sub>3</sub>}

On note φ<sub>{i,c}</sub> pour "La région de germe identifiée par i dans la matrice d'adjacence est coloriée avec la couleur c".

On modélise chaque contrainte par une formule à mettre en CNF :
- **Existence** : chaque germe identifié par i représente une clause (φ<sub>{i,c<sub>0</sub>}</sub> \/ φ<sub>{i,c<sub>1</sub>}</sub> \/ φ<sub>{i,c<sub>2</sub>}</sub> \/ φ<sub>{i,c<sub>3</sub>}</sub>)
- **Unicité** : Soit ψ<sub>{i,c<sub>0</sub>}</sub> = (φ<sub>{i,c<sub>0</sub>}</sub> => (¬φ<sub>{i,c<sub>1</sub>}</sub> /\ ¬φ<sub>{i,c<sub>2</sub>}</sub> /\ ¬φ<sub>{i,c<sub>3</sub>}</sub>)). ψ<sub>{i,c}</sub> prend la couleur c à gauche de l'implication et les autres couleurs à droite. Pour une région d'identifiant i, la contrainte d'unicité est représentée par la formule Ψ<sub>i</sub> = (ψ<sub>{i,c<sub>0</sub>}</sub> /\ ψ<sub>{i,c<sub>1</sub>}</sub> /\ ψ<sub>{i,c<sub>2</sub>}</sub> /\ ψ<sub>{i,c<sub>3</sub>}</sub>).
- **Adjacence** : Soit c une couleur quelconque et iv<sub>0</sub>, iv<sub>1</sub>, ..., iv<sub>n</sub> les identifiants des voisins d'un germe s<sub>i</sub>. Soit ψ<sub>{i,c}</sub> = (φ<sub>{i,c}</sub> => (¬φ<sub>{iv<sub>0</sub>,c}</sub> /\ ¬φ<sub>{iv<sub>1</sub>,c}</sub> /\ ¬φ<sub>{iv<sub>2</sub>,c}</sub>) /\ ... /\ ¬φ<sub>{iv<sub>n</sub>,c}</sub>). Pour une région d'identifiant i, la contrainte d'adjacence est représentée par la formule Ψ<sub>{i,c}</sub> = (ψ<sub>{i,c<sub>0</sub>}</sub> /\ ψ<sub>{i,c<sub>1</sub>}</sub> /\ ψ<sub>{i,c<sub>2</sub>}</sub> /\ ψ<sub>{i,c<sub>3</sub>}</sub>).