This is as simple as it gets as we didn't put anything special for the demo on the homepage, just some static text. We could build it up to show a few images of news, pending orders or whatever we think is useful.
```javascript
/**
 * Basic home page AngularJS view.
 * Currently using a static content.
 */
angular.module('popHome', ['ngRoute'])
.config(['$routeProvider', function ($routeProvider) {
    $routeProvider.when('/home', {
        templateUrl: '/app/home/home.template.html',
        controller: 'HomeController'
    }
)
}])
.controller('HomeController', ['$scope', function HomeController($scope) {
}]);
```
We define our module and say that we use the routing system (ngRoute) and then configure that routing by telling it that we use home.template.html for the content and HomeController for the controller.

The home controller uses the $scope that is injected and we really don't do anything dynamic so no code/function/binding that you usually have.

The home template is:
```html
<section id="order" class="main special">
    <header class="major">
        <h2>AngularJS - POC</h2>
    </header>
    <p>You can create, update and delete orders that are in process. You can also browse the history of orders that have been completed.</p>
</section>
```
[Next Oder Module](../wiki/order-module)