
Each widget can have one or more internal links ( links to application page) : 

```
"links": {
   "link1": {  /*.. */},
   "link2": { /*.. */}
}
```
Example of link: 

```
"operation": {
    "$page": "avancement",  /* link to page avancement */
    "$search": {/*.. */},  /* search parth of location */
```
### Links on lists 

Example : 
```
"links": {
  "default": {
    "$page": "cities",
    "$search": [
      {
         "left": "city",
         "right": "$item.city"
      }
    ]
  }
}

//generated link: #/cities?city=London
```

