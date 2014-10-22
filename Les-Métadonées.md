En lieu d’utiliser le protocole odata ($metadata) pour obtenir des métadonnées on va implémenter me propre protocole plus adapté  aux besoins d’une interface utilisateur.

* [Le format d’URI](#le-format-duri-) 
* [Les types](#les-types) 
* [Les relations](#les-relations) 

### Le format d’URI :


`GET serviceRoot/People('tototiti')`

Réponse:

```
{
    "@odata.context": "serviceRoot/$metadata#People/$entity",
    "@odata.id": "serviceRoot/People('russellwhyte')",
    "@odata.etag": "W/\"08D1694BF26D2BC9\"",
    "@odata.editLink": "serviceRoot/People('tototiti')",
    "UserName": "tototiti",
    "FirstName": "Toto",
    "LastName": "Titi",
    "Emails": [
        "toto@example.com",
        "toto@contoso.com"
    ],
    "AddressInfo": [
        {
            "Address": "187 Suffolk Ln.",
            "City": {
                "CountryRegion": "United States",
                "Name": "Boise",
                "Region": "ID"
            }
        }
    ],
    "Gender": 0
}
```

**Demander le prototype d'une entité**

`GET serviceRoot/$metadata#People/$entity`

```
{
	"Key": [
		{
			"Name": "UserName"
		}
	],
	"Properties": {
		"UserName": {
			"Type": "Edm.String",
			"MaxLength": 10,
			"Title": "User Name"
		},
		"FirstName": {
			"Type": "Edm.String",
			"Title": "First Name"
		},
		"LastName": {
			"Type": "Edm.String",
			"Title": "First Name"
		},
		"Gender": {
			"Title": "Gender",
			"Type": "GenderEnum"
		},
		"Emails": {
			"Title": "Email Adresses",
			"Type": "Collection(Edm.String)"
		},
		"AddressInfo": {
			"Type": "Collection(AddressInfo)"
		}
	},
    "Types": {
        "AddressInfo": {
            "Properties": {
                "Address": {
                    "Type": "Edm.String",
                    "Title": "Address"
                },
                "City": {
                    "Type": "City",
                    "Title": "City"
                }
            }
        },
        "City": {
            "Properties": {
                "CountryRegion": {
                    "Type": "Edm.String",
                    "Title": "Country Region"
                },
                "Name": {
                    "Type": "Edm.String",
                    "Title": "Name"
                },
                "Region": {
                    "Type": "Edm.String",
                    "Title": "Region"
                }
            }
        }
    },
    "Enums": {
        "GenderEnum": {
            "Type": "Edm.Int32",
            "IsFlags": false,
            "Members": [
                {
                    "Name": "male",
                    "Title": "Male",
                    "Value": 0
                },
                {
                    "Name": "female",
                    "Title": "Female",
                    "Value": 1
                }
            ]
        }
    }
}

```




