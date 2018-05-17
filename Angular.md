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


### Restrictions

You can restrict your directives to only be invoked by some of the methods.

The legal restrict values are:

* E for Element name
* A for Attribute
* C for Class
* M for Comment
By default the value is EA, meaning that both Element names and attribute names can invoke the directive.

`<body ng-app="myApp">`

`<w3-test-directive></w3-test-directive>`

`<div w3-test-directive></div>`

`<script>`
`var app = angular.module("myApp", []);`
`app.directive("w3TestDirective", function() {`
    `return {`
        `restrict : "A",`
        `template : "<h1>Made by a directive!</h1>"`
    `};`
`});`
`</script>`

`<p><strong>Note:</strong> By setting the <strong>restrict</strong> property to "A", only the HTML element with the "w3-test-directive" attribute has invoked the directive.</p>`

`</body>`


### The ng-model Directive

With the ng-model directive you can bind the value of an input field to a variable created in AngularJS.

**Two-Way Binding**
The binding goes both ways. If the user changes the value inside the input field, the AngularJS property will also change its value:

**Example:**

`<body>`

`<div ng-app="myApp" ng-controller="myCtrl">`
`Name: <input ng-model="name">`
`<h1>You entered: {{name}}</h1>`
`</div>`

`<script>`
`var app = angular.module('myApp', []);`
`app.controller('myCtrl', function($scope) {`
    `$scope.name = "John Doe";`
`});`
`</script>`

`<p>Change the name inside the input field, and you will see the name in the header changes accordingly.</p>`

`</body>`

**Validate User Input**

The ng-model directive can provide type validation for application data (number, e-mail, required):

`<body>`

`<form ng-app="" name="myForm">`
    `Email:`
    `<input type="email" name="myAddress" ng-model="text">`
    `<span ng-show="myForm.myAddress.$error.email" style="color:red">Not a valid e-mail address</span>`
`</form>`

`<p>Enter your e-mail address in the input field. AngularJS will display an errormessage if the address is not an e-mail.</p>`

`</body>`

**Application Status**

The ng-model directive can provide status for application data (invalid, dirty, touched, error):

`<body>`

`<form ng-app="" name="myForm" ng-init="myText = '23'">`

`Email:`
`<input type="email" name="myAddress" ng-model="myText" required>`
`<p>Edit the e-mail address, and try to change the status.</p>`
`<h1>Status</h1>`
`<p>Valid: {{myForm.myAddress.$valid}} (if true, the value meets all criteria).</p>`
`<p>Dirty: {{myForm.myAddress.$dirty}} (if true, the value has been changed).</p>`
`<p>Touched: {{myForm.myAddress.$touched}} (if true, the field has been in focus).</p>`

`</form>`

`</body>`

**CSS Classes**
The ng-model directive provides CSS classes for HTML elements, depending on their status:

`<style>`
`input.ng-invalid {`
    `background-color: lightblue;`
`}`
`</style>`
`<body>`

`<form ng-app="" name="myForm">`
    `Enter your name:`
    `<input name="myName" ng-model="myText" required>`
`</form>`

`<p>Edit the text field and it will get/lose classes according to the status.</p>`
`<p><b>Note:</b> A text field with the "required" attribute is not valid when it is empty.</p>`

`</body>`

The ng-model directive adds/removes the following classes, according to the status of the form field:

ng-empty
ng-not-empty
ng-touched
ng-untouched
ng-valid
ng-invalid
ng-dirty
ng-pending
ng-pristine


**Root Scope**

All applications have a $rootScope which is the scope created on the HTML element that contains the ng-app directive.
The **rootScope **is available in the entire application.
If a variable has the same name in both the current scope and in the rootScope, the application uses the one in the current scope.

`<body ng-app="myApp">`

`<p>The rootScope's favorite color:</p>`
`<h1>{{color}}</h1>`

`<div ng-controller="myCtrl">`

`<p>The scope of the controller's favorite color:</p>`
`<h1>{{color}}</h1>`

`</div>`

`<p>The rootScope's favorite color is still:</p>`
`<h1>{{color}}</h1>`

`<script>`
`var app = angular.module('myApp', []);`
`app.run(function($rootScope) {`
    `$rootScope.color = 'blue';`
`});`
`app.controller('myCtrl', function($scope) {`
    `$scope.color = "red";`
`});`
`</script>`

`<p>Notice that controller's color variable does not overwrite the rootScope's color value.</p>`

`</body>`

**AngularJS provides filters to transform data:**

* **currency **Format a number to a currency format.
* **date **Format a date to a specified format.
* **filter **Select a subset of items from an array.
* **json **Format an object to a JSON string.
* **limitTo **Limits an array/string, into a specified number of elements/characters.
* **lowercase **Format a string to lower case.
* **number **Format a number to a string.
* **orderBy **Orders an array by an expression.
* **uppercase **Format a string to upper case.

**Examples:**

**#1**
`<body>`

`<div ng-app="myApp" ng-controller="namesCtrl">`

`<p>Looping with objects:</p>`
`<ul>`
  `<li ng-repeat="x in names | orderBy:'country'">`
    `{{ x.name + ', ' + x.country }}`
  `</li>`
`</ul>`

`</div>`

`<script>`
`angular.module('myApp', []).controller('namesCtrl', function($scope) {`
    `$scope.names = [`
        `{name:'Jani',country:'Norway'},`
        `{name:'Carl',country:'Sweden'},`
        `{name:'Margareth',country:'England'},`
        `{name:'Hege',country:'Norway'},`
        `{name:'Joe',country:'Denmark'},`
        `{name:'Gustav',country:'Sweden'},`
        `{name:'Birgit',country:'Denmark'},`
        `{name:'Mary',country:'England'},`
        `{name:'Kai',country:'Norway'}`
        `];`
`});`
`</script>`

`</body>`

**#2**
`<body>`

`<div ng-app="myApp" ng-controller="costCtrl">`

`<h1>Price: {{ price | currency }}</h1>`

`</div>`

`<script>`
`var app = angular.module('myApp', []);`
`app.controller('costCtrl', function($scope) {`
    `$scope.price = 58;`
`});`
`</script>`

`<p>The currency filter formats a number to a currency format.</p>`

`</body>`

**#3**

`<body>`

`<div ng-app="myApp" ng-controller="namesCtrl">`

`<ul>`
  `<li ng-repeat="x in names | filter : 'i'">`
    `{{ x }}`
  `</li>`
`</ul>`

`</div>`

`<script>`
`angular.module('myApp', []).controller('namesCtrl', function($scope) {`
    `$scope.names = [`
        `'Jani',`
        `'Carl',`
        `'Margareth',`
        `'Hege',`
        `'Joe',`
        `'Gustav',`
        `'Birgit',`
        `'Mary',`
        `'Kai'`
    `];`
`});`
`</script>`

`<p>This example displays only the names containing the letter "i".</p>`

`</body>`

**#4**


