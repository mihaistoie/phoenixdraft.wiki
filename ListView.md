This widget allow to show a list. You can customize  the look of items.

Declare an widget listview: 

```
{
	"$config": {
		"datasets": {
			"cities": {},
			"countries": {}
		},
		"links": {
			"default": {
				"$page":  "city-detail",
				"$search": [{"left": "city","right": "$item.city" }]
			}
		},
		"$type": "listview", //listview  widget
		"data": {
			"dataset": "cities", // dataset 
			"search": true,      // show search 
			"pagination": true,  // pagination 
			"$type": "city"      // use listviewitem-city directive to render an item
		}
	}
}

```
`links.default`  -- page detail (`#/city-detail?city=Paris`)

[Back](./Widget-Tasks)

