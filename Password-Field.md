Schema: 

```json
{
    "type": "object",
    "properties": {
        "password": {
            "title": "Password",
            "type": "string",
            "format": "password"
        }
    },
    "states": {
        "password": {
            "isMandatory": true
        }
    }
}
```


Form:

```json
{
  "$type": "block",
  "$items": [
    {
      "type": "block",
      "$items": [
        {
          "$bind": "password"
        },
        {
          "$bind": "$$password"
        }
      ]
    }
  ]
}
```

``$$password`` is a hidden  field used to confirm password.


[Back to UX home](./UX)