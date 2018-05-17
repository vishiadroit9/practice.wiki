# **Angular Notes**
***


AngularJS extends HTML with ng-directives.

* The ng-app directive defines an AngularJS application.
* The ng-model directive binds the value of HTML controls (input, select, textarea) to application data.
* The ng-bind directive binds application data to the HTML view.

AngularJS starts automatically when the web page has loaded.

* The ng-app directive tells AngularJS that the <div> element is the "owner" of an AngularJS application.
* The ng-model directive binds the value of the input field to the application variable name.
* The ng-bind directive binds the innerHTML of the <p> element to the application variable name.

### # AngularJS Directives

As you have already seen, AngularJS directives are HTML attributes with an ng prefix.
The **ng-init** directive initializes AngularJS application variables.

`<div ng-app="" ng-init="firstName='John'">`

`<p>The name is <span ng-bind="firstName"></span></p>`

`</div>`

You can use data-ng-, instead of ng-, if you want to make your page HTML valid.

`<div data-ng-app="" data-ng-init="firstName='Test'">`

`<p>The name is <span data-ng-bind="firstName"></span></p>`

`</div>`

### AngularJS Expressions

AngularJS expressions are written inside double braces: {{ expression }}.
AngularJS will "output" data exactly where the expression is written:

`<div ng-app="">`

  `<p>My first expression: {{ 5 + 5 }}</p>`

`</div>`

AngularJS expressions bind AngularJS data to HTML the same way as the ng-bind directive.

`<div ng-app="">`

  `<p>Name: <input type="text" ng-model="name"></p>`

  `<p>{{name}}</p>`

`</div>`

### AngularJS Applications

AngularJS modules define AngularJS applications.
AngularJS controllers control AngularJS applications.
The ng-app directive defines the application, the ng-controller directive defines the controller.

`<div ng-app="myApp" ng-controller="myCtrl">`

`First Name: <input type="text" ng-model="firstName"><br>`
`Last Name: <input type="text" ng-model="lastName"><br>`
`<br>`
`Full Name: {{firstName + " " + lastName}}`

`</div>`

`<script>`
`var app = angular.module('myApp', []);`
`app.controller('myCtrl', function($scope) {`
    `$scope.firstName= "John";`
    `$scope.lastName= "Doe";`
`});`
`</script>`

**AngularJS Module**

`var app = angular.module('myApp', []);`

**AngularJS Controller**

`app.controller('myCtrl', function($scope) {`
    `$scope.firstName= "John";`
    `$scope.lastName= "Doe";`
`});`
