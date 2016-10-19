Pop.module.js is the entry point for angular. It has the following javascript content:
```javascript
angular.module('pocApp', ['ngRoute', 'pocOrder','pocHome','angularjs-datetime-picker','angularjs-dropdown-multiselect'])
.config(['$locationProvider', '$routeProvider', function ($locationProvider, $routeProvider) {
    $locationProvider.hashPrefix("!");
    $routeProvider.otherwise({ redirectTo: '/home' });
}])
.provider('staticData', function () {
    console.log('staticData constructor');
    this.$get = function ($http) {
        return {
            wsurl: 'http://localhost:49769/api'
        }
    }
});
```
You can get details on what each line means, but here are what I think is important to note. All the modules that will be use by the application are listed (injected) as part of the main module definition.

We use the location provider angular service and provide our basic configuration by telling the system that we use the ! symbol for routing and the default routing is '/home'. Since we don't see '/home' associated with a controller here, it means it's defined in one of the module listed (popHome in our case) or we will get a page without content in the div section with errors in the console. Note that if we do any navigation with a ! in the url path it will try to resolve it using the modules configuration of the route provider and if none match this home page will be used since it's defined as the default (otherwise function on the $routeProvider service).

We also define a provider for static data. In that case it's the url to be used for the web service. This provider can then be used by any of the modules and have access to the url. We have therefore centralized that information. It could go and use $http to get the information instead of this static method, but then, what URL would it use ;)

[Next Home Module](../wiki/home-module)