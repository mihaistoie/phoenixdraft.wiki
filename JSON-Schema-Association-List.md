```javascript
{
	"type": "object",
	"datasources": {
		"countries": {
			"$main": true,
			"$type": "odata",
			"$method": "GET",
			"$params": {
				"$entity": "Country",
				"$top": 10
			}
		}
	},
	"properties": {
		"documents": {
			"type": "array",
			"$reference": "countries",
			"item": {
				"type": "object"
				/* */
			}
		}
	}
}
```

[Back to JSON Schema](./JSON-Schema)