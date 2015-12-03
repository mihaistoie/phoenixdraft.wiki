
Schema: 

```json
{
    "type": "object",
    "datasources": {
        "users": {
            "$main": true,
            "$type": "odata",
            "$method": "GET",
            "$params": {
                "$entity": "Users",
                "$module": "admin",
                "$top": 10,
                "$orderby": "firstName,lastName"
            }
        }
    },
    "properties": {
        "documents": {
            "type": "array",
            "$reference": "users",
            "items": {
                "type": "object",
                "properties": {
                    "id": {
                        "title": "Id (Primary key)",
                        "type": "number"
                    },
                    "firstName": {
                        "title": "First Name",
                        "type": "string"
                    },
                    "lastName": {
                        "title": "Last Name",
                        "type": "string"
                    }
                },
                "links": {
                    "edit": {
                        "title": "Edit"
                    }
                }
            }
        }
    }
}
```


Form:

```json
{
    "type": "block",
    "$items": [
        {
            "$bind": "documents",
            "$widget": "basicgrid",
            "options": {
                "border": true,
                "columns": [
                    {
                        "$bind": "firstName",
                        "$link": {
                            "$page": "edit-user",
                            "$module": "admin",
                            "$search": [
                                {
                                    "left": "id",
                                    "right": "$item.id"
                                }
                            ]
                        }
                    }
                ]
            }
        }
    ]
}
```




[Back to Grid](./Grid)