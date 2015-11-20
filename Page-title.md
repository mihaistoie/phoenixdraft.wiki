By default the title of page is the same as the application title.

To change application, edit the description of the page (by example `/src/{{app_name}}/ui/pages/mypage.json`) and change the property `$title`. 

```
{
	"name": "mypage",
	"$title": "My page",
	"$items": [],
	"$type": "block"
}
```
You can use an expression:

```
"$title": "Operation: {{$url.lbop}}"

```

[Back](./Page-Tasks)
