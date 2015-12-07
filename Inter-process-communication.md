If you have a multi-form page you can access another  form via the Form Manager:

```javascript
$scope.onModelToolChange = function(action, model, form) {
    switch (action.property) {
        case "$links.refresh":
            //get tae form "test" and call the method $refresh
            let lf = form.formManager.formByName("test");
            if (lf) {
                lf.$model.$refresh();
            }
            break;
    }
}

```

[Back to UX home](./UX)