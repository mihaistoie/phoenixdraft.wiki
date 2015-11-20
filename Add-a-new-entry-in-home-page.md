###1. Add a link 

Open file `/src/{{app_name}}/ui/pages/home.json` and add the entry `mylink`

```json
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

###3. Title of the link
Open file `/src/{{app_name}}/widgets/home/home.json` and add the title of link: 
 
```json
{
	"$view": {
		"titlepage": "Bienvenue dans notre gamme Mobilité",
		"links": {
			"detail": "Click here to start",
			"mylink": "My page"
		}
	}
}
```

###4. Icon of the link

In file `/src/{{app_name}}/ui/pages/home.json` you can specify the icon of the link using `$icon`.

```
"mylink": {
	"$page": "mypage",
	"$icon": "myicon"
}
``` 

* Create an image (by example `icon_menu_myicon.png`) and  and put it in `/src/{{app_name}}/widgets/home/img`.
* Add  a ccs class in `/src/{{app_name}}/widgets/home/css/home.less` :

```
.bs-ds-item-icon.myicon {
    background-image: url('@{image-path}/img/icon_menu_myicon.png');
}
```

###4. Avanced 

Go in the `/src/{{app_name}}/widgets/home/` and modify files: 

* Angular directive file: `home.ts`
* Angular template file: `templates/home.html`
* CSS: `css/*.less`
* Images: `img/*.*`

[Back](./Application-Tasks)