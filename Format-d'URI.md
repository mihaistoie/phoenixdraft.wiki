On essaye respecter protocole **odata**.
* le format d'URI
  * pour collections ($filter, $orderby, $top, $skip, $select) 
  * pour entités 



### Demander une liste des ressources
`GET serviceRoot/People`

Réponse: 
```
{
    "@odata.context": "serviceRoot/$metadata#People",
    "@odata.nextLink": "serviceRoot/People?%24skiptoken=10&%24top=10",
    "value": [
        {
            "UserName": "tototiti",
            "FirstName": "toto",
            "LastName": "titi",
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
            "Gender": "Male",
            "Concurrency": 635404796846280400
        },
        ......
        ,
        {
            "UserName": "keithpinckney",
            "FirstName": "Keith",
            "LastName": "Pinckney",
            "Emails": [
                "Keith@example.com",
                "Keith@contoso.com"
            ],
            "AddressInfo": [],
            "Gender": "Male",
            "Concurrency": 635404796846280400
        }
    ]
}
```
### Demander une ressource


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
    "Gender": "Male",
    "Concurrency": 635404797346655200
}
```