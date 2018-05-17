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

You can write expressions wherever you like, AngularJS will simply resolve the expression and return the result.

Example: Let AngularJS change the value of CSS properties.

Change the color of the input box below, by changing its value:

`<p>Change the value of the input field:</p>`

`<div ng-app="" ng-init="myCol='lightblue'">`

`<input style="background-color:{{myCol}}" ng-model="myCol">`

`</div>`

### AngularJS Numbers

AngularJS numbers are like JavaScript numbers:

`<div ng-app="" ng-init="quantity=1;cost=5">`

`<p>Total in dollar: {{ quantity * cost }}</p>`

`</div>`

### AngularJS Objects

AngularJS objects are like JavaScript objects:

`<div ng-app="" ng-init="person={firstName:'John',lastName:'Doe'}">`

`<p>The name is {{ person.lastName }}</p>`

`</div>`

### AngularJS Arrays

AngularJS arrays are like JavaScript arrays:

`<div ng-app="" ng-init="points=[1,15,19,2,40]">`

`<p>The third result is {{ points[2] }}</p>`

`</div>`

### AngularJS Expressions vs. JavaScript Expressions

* Like JavaScript expressions, AngularJS expressions can contain literals, operators, and variables.
* Unlike JavaScript expressions, AngularJS expressions can be written inside HTML.
* AngularJS expressions do not support conditionals, loops, and exceptions, while JavaScript expressions do.
* AngularJS expressions support filters, while JavaScript expressions do not.

### AngularJS Modules

An AngularJS module defines an application.

The module is a container for the different parts of an application.

The module is a container for the application controllers.

Controllers always belong to a module.

**Creating a Module**

A module is created by using the AngularJS function angular.module

`<div ng-app="myApp">...</div>`

`<script>`

`var app = angular.module("myApp", []); `

`</script>`

The "myApp" parameter refers to an HTML element in which the application will run.

Now you can add controllers, directives, filters, and more, to your AngularJS application.

### AngularJS Directives

AngularJS directives are extended HTML attributes with the prefix ng-.

* The ng-app directive initializes an AngularJS application.
* The ng-init directive initializes application data.
* The ng-model directive binds the value of HTML controls (input, select, textarea) to application data.

### Repeating HTML Elements

The ng-repeat directive repeats an HTML element:

`<div ng-app="" ng-init="names=['Jani','Hege','Kai']">`

  `<ul>`

    `<li ng-repeat="x in names">`

      `{{ x }}`

    `</li>`

  `</ul>`

`</div>`


The ng-repeat directive actually clones HTML elements once for each item in a collection.

The ng-repeat directive used on an array of objects:

`<div ng-app="" ng-init="names=[`
`{name:'Jani',country:'Norway'},`
`{name:'Hege',country:'Sweden'},`
`{name:'Kai',country:'Denmark'}]">`

`<ul>`

  `<li ng-repeat="x in names">`

    `{{ x.name + ', ' + x.country }}`

  `</li>`

`</ul>`

`</div>`

### The ng-app Directive

* The ng-app directive defines the root element of an AngularJS application.
* The ng-app directive will auto-bootstrap (automatically initialize) the application when a web page is loaded.

### The ng-init Directive

* The ng-init directive defines initial values for an AngularJS application.
* Normally, you will not use ng-init. You will use a controller or module instead.

### The ng-model Directive

The ng-model directive binds the value of HTML controls (input, select, textarea) to application data.

**The ng-model directive can also:**

* Provide type validation for application data (number, email, required).
* Provide status for application data (invalid, dirty, touched, error).
* Provide CSS classes for HTML elements.
* Bind HTML elements to HTML forms.


### Create New Directives

In addition to all the built-in AngularJS directives, you can create your own directives.
New directives are created by using the **.directive** function.
To invoke the new directive, make an HTML element with the same tag name as the new directive.
When naming a directive, you must use a camel case name, **w3TestDirective**, but when invoking it, you must use - separated name, **w3-test-directive**:

`<body ng-app="myApp">`

`<w3-test-directive></w3-test-directive>`

`<script>`
`var app = angular.module("myApp", []);`
`app.directive("w3TestDirective", function() {`
    `return {`
        `template : "<h1>Made by a directive!</h1>"`
    `};`
`});`
`</script>`

`</body>`


Example to invoke new directive as :+1: 

**Class Name:**

`<body ng-app="myApp">`

`<div class="w3-test-directive"></div>`

`<script>`
`var app = angular.module("myApp", []);`
`app.directive("w3TestDirective", function() {`
    `return {`
        `restrict : "C",`
        `template : "<h1>Made by a directive!</h1>"`
    `};`
`});`
`</script>`

`<p><strong>Note:</strong> You must add the value "C" to the restrict property to be able to invoke the directive from a class name.</p>`

`</body>`

**Comment:**

`<body ng-app="myApp">`

`<!-- directive: w3-test-directive -->`

`<script>`
`var app = angular.module("myApp", []);`
`app.directive("w3TestDirective", function() {`
    `return {`
        `restrict : "M",`
        `replace : true,`
        `template : "<h1>Made by a directive!</h1>"`
    `};`
`});`
`</script>`

`<p><strong>Note:</strong> We've added the <strong>replace</strong> property in this example, otherwise the comment would be invisible.</p>`

`<p><strong>Note:</strong> You must add the value "M" to the <strong>restrict</strong> property to be able to invoke the directive from a comment.</p>`

`</body>`


