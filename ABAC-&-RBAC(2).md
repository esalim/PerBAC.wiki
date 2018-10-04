RBAC
====

Le contrôle d'accès basé sur les rôles (« Role-Based Access Control » (RBAC)) est un modèle de contrôle d'accès à un système d'information dans lequel chaque décision d'accès est basée sur le rôle auquel l'utilisateur est associé. 

Les utilisateurs exerçant des fonctions similaires peuvent être regroupés sous le même rôle. Un rôle, déterminé par une autorité centrale, associe à un sujet des autorisations d'accès sur un ensemble d'objets.



Implementation
=============
Pour l'implementation de ABAC  le Projet [zend-permissions-rbac](https://docs.zendframework.com/zend-permissions-rbac/) sera requis

cloner le projet 

`git clone https://github.com/zendframework/zend-permissions-rbac.git`



Using
=====

**composer.json**
```
{
    "name": "djibril/rbac",
    "type": "project",
    "license": "MIT",
    "require": {
        "zendframework/zend-permissions-rbac": "^3.0"
    },
    "autoload": {
        "psr-4": {
            "MIT\\": "src/"
        }
    }
}
```

**tester.php**
```
<?php
require "vendor/autoload.php";

$rbac1 = new \Zend\Permissions\Rbac\Rbac();
$rbac2 = new \Zend\Permissions\Rbac\Rbac();
$rbac3 = new \Zend\Permissions\Rbac\Rbac();

// creation des differents  roles
$developpeur  = new \MIT\Role('developpeur');
$comptable = new \MIT\Role('comptable');
$secretaire = new \MIT\Role('secretaire');
//ajout des roles 
$rbac1->addRole($developpeur);
$rbac2->addRole($comptable);
$rbac3->addRole($secretaire);

// Ajout des differentes permissions aux differents roles 
 $comptable->addPermission('zoneA');
 $comptable->addPermission('zoneB');
 $comptable->addPermission('zoneC');


$developpeur->addPermission('zoneC');
$developpeur->addPermission('zoneB');


$secretaire->addPermission('zoneB');


// affichage 

$compteur1=0;
$machaine="reserve";

if ($rbac1->isGranted($_POST['uname'], $_POST['psw'])) {

  echo "vous avez la permission";
}
else
{
echo "vous n'avez pas  la permission";
$compteur1=1;

}
$compteur=0;
$monfichier=fopen('infoParking.txt','r+');

if ( $compteur1 == 0){
while(!feof($monfichier))
{

$pieces = explode(":", fgets($monfichier,filesize('infoParking.txt')));

if($pieces[0] == $_POST['zone'] )

{
	if (strcmp($pieces[1], $machaine) == 0)
		{
			$compteur=1;
		}
	else {
		$compteur=0;
		}

}
else {
$compteur=0;
echo " -----cette place n'existe pas ";

	}
}
if ($compteur==0)
{
echo "-------cette place n'est pas libre";
}
else
{
echo "------la place est libre";
}
}
else {
echo "-------vous n'avez pas la permission donc Vous ne pouvez pas accéder a cette place ";
}
fclose($monfichier);
```
**$_POST['uname']**, **$_POST['psw']** sont des infos récupérés a partir du formulaire dans la page **Login.html**

le fichier contient la definition des différents roles qui sont **développeur**,**secrétaire**,**comptable**.
On attribuera  chaque role et une permission a une ressource donnée. L'affichage permettra de montrer le résultat du contrôle d’accès **RBAC**.

