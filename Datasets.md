## Execute dataset from module

```typescript
 var res = {}
 widget.execDataSet(["ds1", "ds2"], { Name: "John" }, function (success) {
    if (success) {
        //res.des1 --> result of ds1 execution 
        //res.des2 --> result of ds2 execution 

    }

 }, res, false);
```

 