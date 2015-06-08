This widget allow to show a list. You can customize  the look of items.

Declare an widget listview: 

```
{
	"$config": {
		"datasets": {
			"cities": {},
			"countries": {}
		},
		"$type": "listview",
		"data": {
			"dataset": "communes",
			"search": true,
			"pagination": true,
			"$type": "commune"
		}
	}
}

```


