Each widget can have one or more datasets: 


```
"datasets": {
   "data1": { "$type": "odata" /*.. */},
   "data2": { "$type": "odata" /*.. */}
}
```

Example of dataset: 


```
"data1": {
    "$type": "basic/odata/...",  /* type of dataset */
    "$data": null, /* default data*/
     // list of events that triggers  execution of dataset
    "$triggers": ["$load", "user-op-changed"], 
    "$params": { }, /* input params binding for dataset */ 
    "$output": { }, /* output binding */,
    "$default": true, /* default dataset */,
    "$emit": "user-op-event", /* emit this event when an item is selected*/ 
    "$updateUrl": {}, /* update search part of url when an item is selected */ 
    "$updateMem": {}, /* update a global memory variable when item is selected */ 
}

```
### ``$type``
Supported datasets: 
* "basic" used for memory data
* "odata" odata service 
* "menu" menu service (returns a json description of menu) 

### ``$params``
For a "basic" dataset,  ``$params`` is always  null or undefined


Example  for "odata" datasets: 

```
"$params": {
    "entity": "SPO_MARCHE", /* "entity": {"type":"string" "value": "SPO_MARCHE"} */
    "$top": 4,              /* "$top": { "type":"int" "value": 4} */
    "$skip": 5,
    "$search": {"field": "commune", "type": "string"},
    "$orderby": "lib",      
    "$filter": {
        "$left" : 'idop',
        "$op" : "eq",
        "$right" : {"type": "string", value:"$url.idop"}
    }

}
```
* ``$search`` Search settings for some (mgdis) odata providers. Otherwise we use params.$search

* ``$url`` URI search part
In the above example we use $url.idop to refer  the search part of url.(for /xxx?idop=1000   $url.idop = 1000)

### ``$output``

Describes how  the result of dataset execution is mapped to output.

Let's assume that result is: 
```
{
   "name": "John"
}
```
No mapping: 

```
"$output": null

// Output: 
{"name": "John"}

```


Custom mapping: 

```
"$output": {
   "nom": "$data.name" // $data is result of dataset execution
}

// Output: 
{"nom": "John"}

```

### ``$emit`` && ``$updateUrl`` && ``$updateMem``
For ``odata`` datasets when en resource is selected or loaded, dataset can emit an event or can update a part of 
uri.

Example: 

```
//simple
"$emit": "item-selected" // when an item is selected dataset emits "item-selected"

//complex
"$emit": {
    "$loaded": "allitems-loaded", // when items are loaded dataset emits "allitems-loaded"
    "$changed": "item-selected" // when an item is selected dataset emits "item-selected"
}


// Uri:  xxx?code=15278&title=Alpha
```
Example: 

```
"$updateUrl": {
   "code": "$item.code", // $item is the selected item
   "title": "$item.tile"
}
// Uri:  xxx?code=15278&title=Alpha
```