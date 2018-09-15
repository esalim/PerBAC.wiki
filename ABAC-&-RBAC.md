# INTRODUCTION
Au cours de notre travail pour trouver le bon modèle CA pour IoT, nous avons analysé plusieurs modèles bien connus, à savoir le contrôle d'accès discrétionnaire (DAC) , le contrôle d'accès basé sur le rôle (RBAC) , [OrBAC] ; D'autres modèles ont examiné AC dans le contexte IoT en considérant leurs contraintes (grand nombre de dispositifs, hétérogénéité, nœuds contraints, ...), mais ils présentent tous des limitations dans l'IoT en ce qui concerne leur approche centralisée ou de nombreux problèmes de mise en œuvre.
Nous pouvons classer les modèles AC à travers trois architectures:
* Modèles centralisés: OrBAC, RBAC .
* Modèles distribués: ABAC [11], UCON, PolyOrBAC , Multi-OrBAC .
* Modèles hybrides: Smart-OrBAC .

Le modele  PerBAC essaie de depasser les limites de ces differents controles d'acces en proposant quelques outils efficaces et simples.
Pour la verification de l'efficacite du model une comparaison s'impose avec des modeles de reference a savoir **ABAC** , **RBAC**.


## ABAC

ABAC est l'un des derniers modèles AC à apparaître qui sont maintenant utilisés à très grande échelle. Il s'agit d'un concept génial de simplification de la gestion du contrôle d'accès ainsi que des règles de contrôle d'accès [11].
ABAC prend la décision d'accorder ou de refuser l'accès aux ressources en évaluant les attributs de diverses entités (objet, sujet, action et environnement). Pour cette raison, les attributs sont le composant principal et le concept clé sur lequel ABAC est construit, ils peuvent être n'importe quelle caractéristique des entités AC qui peuvent les caractériser.
### implementation
Pour l'implementation de ABAC  le Projet [PHP-ABAC](https://github.com/CraftCamp/php-abac) sera requis

cloner le projet 

`git clone https://github.com/CraftCamp/php-abac.git`


  