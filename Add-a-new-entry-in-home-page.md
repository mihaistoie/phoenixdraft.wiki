###1. Add a link 

Open file `/data/application/layouts/home.json` and add the entry `mylink`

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
					},
					"mylink": {
						"$page": "mypage",
						"$icon": "myicon"
					}
				},
				"data": {}
			}
		}
	],
	"$type": "block"
}
```

###2. Create a new [page](./Create-an-empty-page)
