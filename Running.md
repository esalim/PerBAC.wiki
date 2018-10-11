Fonctionnnement
---------------
Basé sur notre analyse de ces différents modèles dans la section précédente. Nous choisissons de construire notre modèle basé principalement sur ABAC comme un modèle global AC standard qui, d'une part utilise le concept d'attributs très avantageux dans les environnements décentralisés IoT, et d'autre part inclut plusieurs concepts abstraits et autres modèles AC génériques tels que RBAC. 

Nous avons travaillé pour enrichir ABAC avec non seulement des fonctionnalités supplémentaires d'OrBAC et de ses extensions, mais avec notre approche de sécurité originale qui répond aux exigences de base de l'IoT.



Perbac se base sur 3 entites a savoir :

`Policy Information Point`

`Policy Access Point`

`Policy Decision Point`

**Policy Information Point**

PIP(Policy Information Point) comme son nom l'indique est en rapport avec les infos.En effet c'est l'entite qui  est charge d'extraire des infos supplementaires sur le User dans la base de donnees. le fichier **JSONattributs.json** contient les infos sur chaque User du parking.l'extraction des infos supplementaires permettra un meilleur controle

**Policy Access Point**

Entite qui permet la gestion des politiques d'acces aux ressources demandees.Les Permissions sont dans le fichier **JSONPermission.json** .

**Policy Decision Point**

PDP(Policy Decision Point) joue le role du maestro dans un orchestre. En effet c'est l'entite qui coordonne toutes  ces connexions.Elle recoit les donnees du noeud central et envoie une requete au PIP a fin d'extraire les informations supplementaires du USER. PDP enverra une requete au PAP pour la verification de la permission. 

