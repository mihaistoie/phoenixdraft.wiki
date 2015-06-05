1. Add a new link
Open file /data/application/layouts/home.json

```
{
	"name": "home",
	"$theme": "main",
	"$items": [
		{
			"$config": {
				"$titleIsHidden": true,
				"$type": "home",
				"$schema": "home",
				"links": {
					"detail": {
						"$page": "detail",
						"$icon": "detail" 
					}
				},
				"data": {}
			}
		}
	],
	"$type": "block"
}
```