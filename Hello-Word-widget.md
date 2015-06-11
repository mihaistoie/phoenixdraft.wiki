Go in the folder `/application/widgets` and create a folder `hello`.


Code file : `/application/widgets/hello/hello.js`: 

```
//directive widget-hello
(function ($p, local) {
  'use-strict';
  var app = local.angular.module($p.application.name);
  app.directive('widgetHello', [function () {
    return {
      scope: {
        links: '=', // links
        props: '=', // $title, $titleIsHidden, $height, data - see widget definition
        data: '=' // data[dataset_name] or  data.view
      },
      restrict: 'E',
      templateUrl: './templates/hello.html'
    };
  }]);
})(this.Phoenix, this);
```

Template : `/application/widgets/hello/hello.html`: 

```
 <h3>Hello word !</h3>
 <p class="bs-hello-color">{{::data.view.$view.version}}</p>
```
Localisation: ``/application/widgets/hello/hello.json`: 

```
{
  "$view": {
      "version": "1.0.0"
  }
}

```

Styles  : ``/application/widgets/hello/css/hello.less`: 

```
.bs-hello-color {
	color: green;
}

```

[Back](./Widget-Tasks)
