En lieu d’utiliser le protocole odata ($metadata) pour obtenir des métadonnées on va implémenter me propre protocole plus adapté  aux besoins d’une interface utilisateur.

* [Le format d’URI](#le-format-duri-) 
* [Les types](#les-types) 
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
		
### Les types

Pour spécifier le type d’une propriété on utilise `$type`.
Les type simples: 
* `string`
* `int`
* `number`
* `date`
* `datetime`

Les type blob: 
* `image`

Les type énuméré: 

```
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
}
```

Les type `array`: 

```
  // Array of strings
  "Emails": {
     "$type": "array",
     "$item": {
       "$type": "string",
       "$format": "email"
     }
  }

```
Les type `object`: 

```
  "Address": {
     "$type": "object",
     "$item": {
       "$properties": {
            "Address1": {
                 "$type": "string"
             },
            "Address2": {
                 "$type": "string"
             }
        }
     }
  }

```

### Les relations

**Relation de type référence**

`GET serviceRoot/$prototype#Address/$entity`

Réponse: 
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
		}
        }
}
```



