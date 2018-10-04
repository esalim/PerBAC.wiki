### INTRODUCTION

Comme toutes les technologies émergentes, l'Internet des Objets connaît des difficultés de croissance. Naturellement, certains utilisateurs craignent que leurs données puissent être compromises par des appareils connectés à Internet. Et d'une certaine manière, plus vous avez d'appareils connectés à internet, plus vous êtes à risque.

Cet ainsi que l'utilisation d'un contrôle d’accès s’avère  nécessaire pour restreindre  la permission d'un user a une ressource donnée. Chacun des protocoles utilises a des avantages comme des inconvénients le tout étant relatif au contexte d'application 

Le model  PerBAC essaie de dépasser les limites de ces différents contrôles d’accès en proposant quelques outils efficaces et simples.

Pour la verification de l’efficacité du model une comparaison s'impose avec des models de reference a savoir **ABAC** , **RBAC**.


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
 ```
{
    "attributes": {
        "main_user": {
            "class": "PhpAbac\\Example\\User",
            "type": "user",
            "fields": {
                "id": {
                    "name": "ID"
                },
                "age": {
                    "name": "Age"
                },
                "parentNationality": {
                    "name": "Nationalité des parents"
                },
                "hasDoneJapd": {
                    "name": "JAPD"
                },
                "hasDrivingLicense": {
                    "name": "Permis de conduire"
                },
                "visas": {
                    "name": "Visas"
                }
            }
        },
        "vehicle": {
            "class": "PhpAbac\\Example\\Vehicle",
            "type": "resource",
            "fields": {
                "origin": {
                    "name": "Origine"
                },
                "owner.id": {
                    "name": "Propriétaire"
                },
                "manufactureDate": {
                    "name": "Date de sortie d'usine"
                },
                "lastTechnicalReviewDate": {
                    "name": "Dernière révision technique"
                }
            }
        },
        "country": {
            "class": "PhpAbac\\Example\\Country",
            "type": "resource",
            "fields": {
                "name": {
                    "name": "Nom du pays"
                },
                "code": {
                    "name": "Code international"
                }
            }
        },
        "visa": {
            "class": "PhpAbac\\Example\\Visa",
            "type": "resource",
            "fields": {
                "country.code": {
                    "name": "Code Pays"
                },
                "lastRenewal": {
                    "name": "Dernier renouvellement"
                }
            }
        },
        "environment": {
            "service_state": {
                "name": "Statut du service",
                "variable_name": "SERVICE_STATE"
            }
        }
    },
    "rules": {
        "nationality-access": {
            "attributes": {
                "main_user.age": {
                    "comparison_type": "numeric",
                    "comparison": "isGreaterThan",
                    "value": 18
                },
                "main_user.parentNationality": {
                    "comparison_type": "string",
                    "comparison": "isEqual",
                    "value": "FR"
                },
                "main_user.hasDoneJapd": {
                    "comparison_type": "boolean",
                    "comparison": "boolAnd",
                    "value": true
                }
            }
        },
        "vehicle-homologation": {
            "attributes": {
                "main_user.hasDrivingLicense": {
                    "comparison_type": "boolean",
                    "comparison": "boolAnd",
                    "value": true
                },
                "vehicle.lastTechnicalReviewDate": {
                    "comparison_type": "datetime",
                    "comparison": "isMoreRecentThan",
                    "value": "-2Y"
                },
                "vehicle.manufactureDate": {
                    "comparison_type": "datetime",
                    "comparison": "isMoreRecentThan",
                    "value": "-25Y"
                },
                "vehicle.owner.id": {
                    "comparison_type": "user",
                    "comparison": "isFieldEqual",
                    "value": "main_user.id"
                },
                "vehicle.origin": {
                    "comparison_type": "array",
                    "comparison": "isIn",
                    "value": [ "FR",  "DE","IT", "L", "GB",  "P","ES","NL",  "B" ]                                         
                                   },
                "environment.service_state": {
                    "comparison_type": "string",
                    "comparison": "isEqual",
                    "value": "OPEN"
                }
            }
        },
        "gunlaw": {
            "attributes": {
                "main_user.age": {
                    "comparison_type": "numeric",
                    "comparison": "isGreaterThan",
                    "value": 21
                }
            }
        },
        "travel-to-foreign-country": {
            "attributes": {
                "main_user.age": {
                    "comparison_type": "numeric",
                    "comparison": "isGreaterThan",
                    "value": 18
                },
                "main_user.visas": {
                    "comparison_type": "array",
                    "comparison": "contains",
                    "with": {
                        "visa.country.code": {
                            "comparison_type": "string",
                            "comparison": "isEqual",
                            "value": "dynamic"
                        },
                        "visa.lastRenewal": {
                            "comparison_type": "datetime",
                            "comparison": "isMoreRecentThan",
                            "value": "-1Y"
                        }
                    }
                }
            }
        }
    }
}

```


ABAC étant protocole d’accès base sur les attributs des différentes entités.le fichier **policy_rules.yml** contient l'ensemble des politiques d’accès propre a notre ABAC.


**User.php**
```
<?php

use PhpAbac\Example\User;

return [
    (new User())
    ->setId(1)
    ->setName('John Doe')
    ->setAge(36)
    ->setParentNationality('FR')
    ->addVisa($visas[0])
    ->addVisa($visas[1])
    ->setHasDoneJapd(false)
    ->setHasDrivingLicense(true)
    ->setCountry('FR'),
    (new User())
    ->setId(2)
    ->setName('Thierry')
    ->setAge(24)
    ->addVisa($visas[2])
    ->setParentNationality('FR')
    ->setHasDoneJapd(false)
    ->setHasDrivingLicense(false),
    (new User())
    ->setId(3)
    ->setName('Jason')
    ->setAge(17)
    ->setParentNationality('FR')
    ->setHasDoneJapd(true)
    ->setHasDrivingLicense(true)
    ->setCountry('FR'),
    (new User())
    ->setId(4)
    ->setName('Bouddha')
    ->setAge(556)
    ->setParentNationality('FR')
    ->setHasDoneJapd(true)
    ->setHasDrivingLicense(false),
    (new User())
    ->setId(5)
    ->setName('Mickey')
    ->setAge(22)
    ->setParentNationality('FR')
    ->setHasDoneJapd(true)
    ->setHasDrivingLicense(false)
    ->setCountry('US')
];

```

Le fichier retourne un ensemble d'objet  de la classe **User.php**. Elle retourne les objets sous forme de tableau de dimension 4.Chaque case du  tableau constitue un Objet users avec ces attributs.  



**Vehicles.php**
```
<?php

use PhpAbac\Example\Vehicle;

return [
    (new Vehicle())
    ->setId(1)
    ->setOwner($users[0])
    ->setBrand('Renault')
    ->setModel('Mégane')
    ->setLastTechnicalReviewDate(new \DateTime('-1 year'))
    ->setManufactureDate(new \DateTime('-3 years'))
    ->setOrigin('FR')
    ->setEngineType('diesel')
    ->setEcoClass('C'),
    (new Vehicle())
    ->setId(2)
    ->setOwner($users[2])
    ->setBrand('Fiat')
    ->setModel('Stilo')
    ->setLastTechnicalReviewDate(new \DateTime('-7 years'))
    ->setManufactureDate(new \DateTime('-14 years'))
    ->setOrigin('IT')
    ->setEngineType('diesel')
    ->setEcoClass('C'),
    (new Vehicle())
    ->setId(3)
    ->setOwner($users[0])
    ->setBrand('Alpha Roméo')
    ->setModel('Mito')
    ->setLastTechnicalReviewDate(new \DateTime('-2 years'))
    ->setManufactureDate(new \DateTime('-4 years'))
    ->setOrigin('FR')
    ->setEngineType('gasoline')
    ->setEcoClass('D'),
    (new Vehicle())
    ->setId(4)
    ->setOwner($users[3])
    ->setBrand('Fiat')
    ->setModel('Punto')
    ->setLastTechnicalReviewDate(new \DateTime('-1 year'))
    ->setManufactureDate(new \DateTime('-6 years'))
    ->setOrigin('FR')
    ->setEngineType('diesel')
    ->setEcoClass('B'),
];

```
La definition des classes  **User.php**  & **Vehicles.php**  permet de tester le fonctionnement du controle d'acces **ABAC**.