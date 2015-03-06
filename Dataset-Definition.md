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
    "$output": { }, /* output binding */ 
}

```
### ``$type``
Supported datasets: 
* "basic" used for memory data
* "odata" service odata

### ``$params``
For a "basic" dataset,  ``$params`` is always  null or undefined


Example  for "odata" datasets: 

```
"$params": {
    "entity": "SPO_MARCHE", /* "entity": {"value": "SPO_MARCHE"} */
    "$top": 4,              /* "$top": { "value": 4} */
    "$skip": 5,             
    "$orderby": "lib",      
    "$filter": {
        "$left" : {"type": "literal", "value": 'idop'}
        "$op" : "eq",
        "$right" : {"type": "string" "value": {"type":"expression", value:"$url.idop"}}
    }

}
```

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

