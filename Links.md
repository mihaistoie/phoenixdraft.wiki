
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

### Links on widgets

#### Links by url  

Allow to add a link to a page.       

Example : 

```
<a href="page://communes?replace=true&xxx=typologie.nblogtcoll">Communes</a>
<button data-phoenix-href="page://communes?replace=true&xxx=typologie.nblogtcoll">Communes</button>

```

#### Links by name

You can reference a link defined in widget:

Example : 

```
//widget config
"links": {
   "link1": {  /*.. */},
   "link2": { /*.. */}
}

//In html:  

<a href="#" data-phoenix-href="link://link1">Communes</a>
<div data-phoenix-href="link://link1">Communes</div>
```

