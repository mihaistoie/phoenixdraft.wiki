```javascript
{
	"type": "object",
	"datasets": {
		"countries": {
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
			"reference": true,
			"item": {
				"type": "object"
				/* */
			}
		}
	}
}
```

[Back to JSON Schema](./JSON-Schema)