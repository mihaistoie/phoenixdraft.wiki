## Execute dataset from module

```
 var res = {}
 widgtet.execDataSet(["ds1", "ds2"], { Name: "John" }, function (success, error) {
    if (success) {
        //res.des1 --> result of ds1 execution 
        //res.des2 --> result of ds2 execution 

    }

 }, res, false);
```

 