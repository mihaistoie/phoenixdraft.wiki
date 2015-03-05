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
    "$default": null, /* default data*/
    /* list of events that triggers  execution of dataset*/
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
For a "basic" dataset,  ``$params`` always  is null or undefined


Example  for "odata" datasets: 

```
{
    "entity": "SPO_MARCHE", /* "entity": {"$type":"value", "$value": "SPO_MARCHE"} */
    "$top": 4,              /* "$top": {"$type":"value", "$value": 4} */
    "$skip": 5,             
    "$orderby": "lib",      
    "$filter": {
        "$left" : {"type": "literal", "value": 'idop'}
        "$op" : "eq",
        "$right" : {"type": "string" "value": {}}
    }

}
```