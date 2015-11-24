```javascript
{
	"type": "object",
	"datasets": {
		"countries": {
                        "$load": "auto",
			"$type": "odata",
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