RBAC
====

Role-Based Access Control (RBAC) is an access control model in which each access decision is based on the role to which the user is associated. 

Users performing similar functions can be grouped under the same role. A role, determined by a central authority, associates a subject with access authorizations to a set of objects.



Implementation
=============
To implement ABAC the Project [zend-permissions-rbac] (https://docs.zendframework.com/zend-permissions-rbac/) will be required

clone le projet 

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

// create  roles
$developpeur  = new \MIT\Role('developpeur');
$comptable = new \MIT\Role('comptable');
$secretaire = new \MIT\Role('secretaire');
// add  roles 
$rbac1->addRole($developpeur);
$rbac2->addRole($comptable);
$rbac3->addRole($secretaire);

// add permissions to roles 
 $comptable->addPermission('zoneA');
 $comptable->addPermission('zoneB');
 $comptable->addPermission('zoneC');


$developpeur->addPermission('zoneC');
$developpeur->addPermission('zoneB');


$secretaire->addPermission('zoneB');


// Display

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
**$_POST['uname']**, **$_POST['psw']** are information retrieved from the form on the page **Login.html**


The file contains the definition of the different roles, namely **developer**, **secretary**, **accountant**.
Each role and permission will be assigned to a given resource. The display permits to show the result of the access control model **RBAC**.

