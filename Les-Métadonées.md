En lieu d’utiliser le protocole odata ($metadata) pour obtenir des métadonnées on va implémenter me propre protocole plus adapté  aux besoins d’une interface utilisateur.

* [Le format d’URI](#le-format-duri-) 
* [Les types simples](#les-types-simples) 
* [Les relations](#les-relations) 

### Le format d’URI :

**Demander le prototype d'une liste des ressources**

`GET serviceRoot/$prototype#People`

```
{
    "$properties": {
        "value": {
            "$type": "array",
            "$item": {
                "$type": "object",
                "$properties": {
                    "UserName": {
                        "$type": "string",
                        "$title": "User Name"
                    },
                    "FirstName": {
                        "$type": "string",
                        "$sortable": true,
                        "$filtrable": true, 
                        "$title": "First Name"
                    },
                    "LastName": {
                        "$type": "string",
                        "$title": "First Name"
                    },
                    "Gender": {
                        "$type": "string",
                        "$enums": [
                            {
                                "$value": "male",
                                "$title": "Male"
                            },
                            {
                                "$value": "female",
                                "$title": "Female"
                            }
                        ]
                    },
                    "Emails": {
                        "$type": "array",
                        "$item": {
                            "$type": "string",
                            "$format": "email"
                        }
                    },
                    "AddressInfo": {
                        "$type": "array",
                        "$item": {
                            "$type": "object",
                            "$properties": {
                                "Address": {
                                    "$type": "string",
                                    "$title": "Address "
                                },
                                "City": {
                                    "$type": "string",
                                    "$item": {
                                        "$properties": {}
                                    }
                                }
                            }
                        }
                    }
                }
            }
        }
    }
}
```

**Demander le prototype d'une entité**

`GET serviceRoot/$prototype#People/$entity`

```
{
	"$properties": {
		"UserName": {
			"$type": "string",
			"$title": "User Name"
		},
		"FirstName": {
			"$type": "string",
			"$title": "First Name"
		},
		"LastName": {
			"$type": "string",
			"$title": "First Name"
		},
		"Gender": {
			"$type": "string",
			"$enums": [
				{
					"$value": "male",
					"$title": "Male"
				},
				{
					"$value": "female",
					"$title": "Female"
				}
			]
		},
		"Emails": {
			"$type": "array",
			"$item": {
				"$type": "string",
				"$format": "email"
			}
		},
		"AddressInfo": {
			"$type": "array",
			"$item": {
				"$type": "object",
				"$properties": {
					"Address": {
						"$type": "string",
						"$title": "Address "
					},
					"City": {
						"$type": "string",
						"$item": {
							"$properties": {}
						}
					}
				}
			}
		}
	}
}
```
		
### Les types simples

Pour spécifier le type d’une propriété on utilise `$type`


### Les relations