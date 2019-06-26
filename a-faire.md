* affecter métier et clan via des événements à proba

=> c'est un peu naze de casser le déroulement naturel de l'aventure en créant eds tas d'effets qui ne servent qu'à appliquer des caracs

=> différencier les sélecteurs d'événements/effets qui ont un effet narratif des sélecteurs d'effets sur carac qui n'ont rien à afficher ou au moins qui ne doivent pas interrompre et détourner la suite de l'enchainement des effets (en gros le fait qu'ils soient dans le même événement sans avoir d'enchainement logique est bof, ils rendent l'effets bordellique alors qu'il devrait être une forme d'arbre qui ensuite rnvoit toute ses branche sur un nouveau tronc)

=> créer une nouvelle classe NoeudNarratif qui contient les noeuds ayant un affichage et sur lesquels le joueur peut s'arrêter. On lui tranférerait donc m_Texte, m_Nom, m_Img etc tandis que noeud deviendrait plus "pur" et ne contiendrait que les modifications de caracs, goto et je ne sais quoi. Et quand on est envoyé vers eux on se contente de les exécuter sans interrompre la narration. Ils sont stockés dans des structure spécifique comme le sélectionneur de noeud qui devient encore plus polyvalents (gotoevt, go_to_effet, exécute neud simple) => effets et evts héritent donc de NoeudNarratif

----
quand les infos auront été extraites :
* ajouter descriptions au clan