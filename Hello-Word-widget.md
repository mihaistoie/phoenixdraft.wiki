Go in the folder `/src/{app_name}/widgets` and create a folder `hello`.


Code file : `/src/{app_name}/widgets/hello/hello.ts`: 

```typescript
/// <reference path="../../../../public/libs/phoenix-cli/dist/phoenix.d.ts" />
/// <reference path="../../../../public/libs/phoenix-cli/typings/angularjs/angular.d.ts" />
namespace Phoenix {
  export module myModule {
    let
      _application = application,
    var app = angular.module(_application.name);
    app.directive('widgetHello', [function() {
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
  }
}

```

Template : `/src/{app_name}/widgets/hello/hello.html`: 

```html
 <h3>Hello word !</h3>
 <p class="bs-hello-color">{{::data.view.$view.version}}</p>
```
Localisation: `/src/{app_name}/widgets/hello/hello.json`: 

```json
{
  "$view": {
      "version": "1.0.0"
  }
}

```

Styles  : ``/src/{app_name}/widgets/css/hello.less`: 

```css
.bs-hello-color {
	color: green;
}

```

[Back](./Widget-Tasks)