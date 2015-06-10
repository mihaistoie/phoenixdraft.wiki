Go in the folder `/public/application/widgets` and unzip the file  `/tutorials/hello.zip`.


Code source: `hello.js`: 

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

Template : `templates/hello.html`: 

```
 <h3>Hello word !</h3>
 <p class="bs-hello-color">{{::data.view.$view.version}}</p>
```
Resources : `hello.json`: 

```
{
  "$view": {
      "version": "1.0.0"
  }
}

```

Styles  : `/css/less/hello.less`: 

```
.bs-hello-color {
	color: green;
}

```

[Back](./Widget-Tasks)
