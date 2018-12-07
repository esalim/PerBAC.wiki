### INTRODUCTION

Like all emerging technologies, the Internet of Things is experiencing growing difficulties. Naturally, some users fear that their data may be compromised by other connected devices. And in a way, the more devices you have connected to the Internet, the more the risk you face.

Thus the use of access control is necessary to restrict user's permission to a given resource. Each of the protocols used has advantages as well as disadvantages, all of which are related to the application context 

The PerBAC model tries to overcome the limitations of these different access control models by offering an effective and IoT-adapted solution.

For the verification of the efficiency of the model a comparison with reference models is necessary, namely with **ABAC** and **RBAC**.


## ABAC

ABAC is one of the latest AC models that are now being used on a very large scale. It is a brilliant concept for simplifying access control management and access control rules.
ABAC makes the decision to grant or deny access to resources by assessing the attributes of various entities (object, subject, action and environment). For this reason, attributes are the main component and the key concept on which ABAC is built, they can be any characteristic of the AC entities that can characterize them.

### implementation
To implement ABAC, the Project [PHP-ABAC](https://github.com/CraftCamp/php-abac) will be required

clone the project 

`git clone https://github.com/CraftCamp/php-abac.git`

### Using 
```
<?php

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
```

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



ABAC being an access protocol model based on the attributes. The file **policy_rules.yml** contains all the access policies specific to our ABAC.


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

The file returns a set of objects of the class **User.php**. It returns the objects in the form of a table of 4 dimensions. each cell of the table constitutes an Object users with these attributes.  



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
The definition of the **User.php** & **Vehicles.php** classes allows to test the functioning of the access control model **ABAC**.