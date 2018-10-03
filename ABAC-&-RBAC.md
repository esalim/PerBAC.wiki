### INTRODUCTION

Comme toutes les technologies émergentes, l'Internet des Objets connaît des difficultés de croissance. Naturellement, certains utilisateurs craignent que leurs données puissent être compromises par des appareils connectés à Internet. Et d'une certaine manière, plus vous avez d'appareils connectés à internet, plus vous êtes à risque.Cet ainsi que l'utilisation d'un contrôle d’accès s’avère  nécessaire pour restreindre  la permission d'un user a une ressource donnée. Chacun des protocoles utilises a des avantages comme des inconvénients le tout étant relatif au contexte d'application 

Le model  PerBAC essaie de dépasser les limites de ces différents contrôles d’accès en proposant quelques outils efficaces et simples.

Pour la verification de l’efficacité du model une comparaison s'impose avec des modeles de reference a savoir **ABAC** , **RBAC**.


## ABAC

ABAC est l'un des derniers modèles AC à apparaître qui sont maintenant utilisés à très grande échelle. Il s'agit d'un concept génial de simplification de la gestion du contrôle d'accès ainsi que des règles de contrôle d'accès [11].
ABAC prend la décision d'accorder ou de refuser l'accès aux ressources en évaluant les attributs de diverses entités (objet, sujet, action et environnement). Pour cette raison, les attributs sont le composant principal et le concept clé sur lequel ABAC est construit, ils peuvent être n'importe quelle caractéristique des entités AC qui peuvent les caractériser.
### implementation
Pour l'implementation de ABAC  le Projet [PHP-ABAC](https://github.com/CraftCamp/php-abac) sera requis

cloner le projet 

`git clone https://github.com/CraftCamp/php-abac.git`

### Using 
`<?php

    require_once('vendor/autoload.php');

    use PhpAbac\Abac;

    $countries = include('tests/fixtures/countries.php');
    $visas = include('tests/fixtures/visas.php');
    $users = include('tests/fixtures/users.php');
    $vehicles = include('tests/fixtures/vehicles.php');

    $abac = new Abac([__DIR__.'/tests/fixtures/policy_rules.yml']);

    putenv('SERVICE_STATE=OPEN');

    $user1Vehicle = $abac->enforce('vehicle-homologation', $users[0], $vehicles[0]);
    if ($user1Vehicle === true) {
        echo("GRANTED : The vehicle 1 is able to be approved for the user 1\n");
    } else {
        echo("FAIL : The system didn't grant access\n");
    }
`

**policy_rules.yml**

