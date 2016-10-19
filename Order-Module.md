That is the module that really uses angular to it's full potential and the focus of the demo. The user needs to click on the Orders menu to access it (i.e. '/#!/order' url). This is why the module is defined as:
```javascript
angular.module('popOrder', ['ngRoute','popApp'])
.config(['$routeProvider', function ($routeProvider) {
    $routeProvider.when('/order', {
        templateUrl: '/app/order/order.template.html',
        controller: 'OrderController',
        resolve: {
            'data': 'staticData'
        }
    });
}])
```
Anything that has !/order will trigger this module. The ! is from the definition of hash prefix in the main module and the /order from the above configuration.

Note that in addition to the ngRoute module, we also added our own main module (popApp). This is to have access to the staticData provider it defines. We pass the static data object using the 'resolve' system of the route provider. It only works if it's through a provider and won't work as a service or factory as explained in the documentation.

We then define the controller
```javascript
.controller('OrderController', ['$scope', '$http', '$location','data', function ($scope,$http,$location,data) {
    console.log('initializing order');
    $scope.orders = [{}];
    $scope.order = {};
    $scope.promotion = {};
    $scope.sign = {};
    // Would normally do $http calls to get information from DB. If the info is used in more then one place or might be in the future, a service should provide it instead of a direct call to $http.
    // For this demo, we 'hard code' the values.
    $scope.data = {
        msg: 'Loading orders!',
        msgList: [],
        shipLst: [{ value: 1, text: 'HQ' }, { value: 2, text: 'Division' }, { value: 4, text: 'Store' }],
        signTypeLst: [{ value: 1, text: 'Banner' }, { value: 2, text: 'Danlger' }, { value: 3, text: 'Door Banner Sml' }, { value: 4, text: 'Door Banner Med' }, { value: 5, text: 'Door Banner Lrg' }, { value: 6, text: 'Window Banner Sml' }, { value: 7, text: 'Window Banner Med' }, { value: 8, text: 'Window Banner Lrg' }, { value: 9999, text: 'Miscellianeous' }],
        stockLst: [{ value: 1, text: '.012 White' }, { value: 2, text: '.020 White' }, { value: 3, text: '.012 Transparent' }, { value: 4, text: '.020 Transparent' }, { value: 5, text: '.020 Magnet' }, { value: 6, text: '.040 Magnet' }],
        storeLst: [{ value: 1, text: 'Tampa' }, { value: 2, text: 'Clearwater' }, { value: 100, text: 'Manhatan' }, { value: 101, text: 'New-Jersey' }, { value: 200, text: 'San-Francisco' }, { value: 201, text: 'Oakland' }],
        divisionLst: [{ value: 1, text: 'Tampa Area' }, { value: 2, text: 'NY Area' }, { value: 3, text: 'San-Francisco Area' }],
        hqLst: [{ value: 1, text: 'Tampa HQ' }]
    };
    $scope.signShipToSettings = { displayProp: 'text', idProp: 'value', externalIdProp: 'shipValue' };
    // Get the list of orders of the customer for initial display
    $http({
        method: 'GET',
        url: data.wsurl + '/Order/All?customerId=1'
    }).then(function success(response) {
        $scope.orders = response.data;
        $scope.sendMessage('');
    }, function errors(response) {
        $scope.data.msg = "Got errors fetching orders!" + response.status;
    });
```
The controller is defined as using the $scope, $http, $location service as well as an injected object called data. That object is what the resolver will inject from the staticData definition in the routing (i.e. 'data': 'staticData').

We then go ahead and initialize all the scope variables we will use:
$scope.orders is the list of orders this client has. It is initialized to an empty object to ensure that we have the object defined when trying to use it in the template. We then call the Web Service through the $http service to get the list for this customer (i.e. always 1 for the demo).
$scope.order is the order that was selected or added.
$scope.promotion is the promotion that was selected or added.
$scope.sign is the sign that was selected or added.
$scope.data contains elements use in the page namely the message to display to the user and the dropdown values to be used for shipping to, sign type and stock.

This is followed by the definition of the functions added to $scope so that they can be used in the template. For Order, Promotion and Sign, we have the usual add, save, update and delete. Note that the Add only adds on the UI and is only persisted once the Save button is clicked and the associated save function defined in the scope object is triggered.

From here I think the best way to understand the application is to show snippets of the HTML template and the associated code.
##Message
Let's start with the way we display messages to the user after he did an action.
Template:
```html
<p id="pageMsg">{{data.msg}}</p>
```
Javascript:
```javascript
    $scope.sendMessage = function (msg) {
        $scope.data.msg = msg;
    }
```
I wrapped the function to send message to the user in a function so that if we want to change how it's done we have a centralized place to make the change instead of going through all we would have $scope.data.msg = … The sendMessage is called in multiple places to indicate success or failure on an action like 'Order saved!'. This is a straightforward example of AngularJS data binding.
##Add Order
Next we have the ability to Add an order from the table listing the orders for that customer.
Template:
```html
<span><a href="" id="addOrderButton" ng-click="addOrder()" class="col-sm-4 button small">Add</a></span>
```
Javascript:
```javascript
    // Adds an unsaved order to the list
    $scope.addOrder = function () {
        $scope.order = { 'name': 'New', 'isNew': 'true', 'status':'Draft','promotions': [], 'isLoaded':'false','customerId':'1'};
        $scope.orders.push($scope.order);
        $scope.sign = {};
        $scope.promotion = {};
        $scope.sendMessage('');
        $scope.clearFieldIndicators($scope.getOrderFieldLst());
    };
```
The ng-click instructs angular to execute the addOrder() function from the current scope. We have defined that function to set the scope order object with default values and add it to the end of the list of orders:$scope.orders.push($scope.order). We then make sure that we tell the system that there is no promotion or sign selected for that order. We clear any existing message and also clear any existing angular field state on the order detail fields since we are starting from scratch (i.e. the fields are pristine).
##Field indicators
We need to have the field state clear as we use style sheet to indicate to the user required fields that have not been touched yet (i.e. field is still pristine) using:
```css
input.ng-invalid.ng-pristine,select.ng-invalid.ng-pristine {
	border-color: orange;
	outline-color: orange;
    background-color: rgba(211, 124, 4, 0.70);
}
```
We also use style sheet to indicate to the user that the field has an error:
```css
input.ng-invalid.ng-dirty,select.ng-invalid.ng-dirty {
	border-color: red;
	outline-color: red;
    background-color: rgba(222, 60, 60, 0.70);
}
```
And finally a style sheet to indicate the user changed a value and the value is valid.
```css
input.ng-dirty,select.ng-dirty {
	border-color: burlywood;
	outline-color: burlywood;
    background-color: rgba(222, 184, 135, 0.70);
}
```
All those styles gives a visual clue to the user of what they have done. For example, after an Add fields would highlight required field but not show any invalid messages. Once the user starts entering information, error messages if applicable would be shown. Once the user clicks on the Add and there was no problem, the fileds state and associated visual effect will be reset telling the user that the information is saved and hasn't been changed since last save.
##Order Save
As per above, the order has been added and by adding it we are displaying the order detail section using the following the template:
```html
            <div ng-show="(order.name || orderform.ordername.$dirty || order.isNew=='true')">
                <div class="dataentry" ng-show="!(promotion.promoText || promotion.isNew=='true') && !(sign.signType || sgn.isNew=='true')">
                    <strong>{{order.name}} order</strong>
                    <table class="layout">
                        <tr>
                            <td>Name</td>
                            <td>
                                <input type="text" name="ordername" ng-model="order.name" required pattern="[a-zA-Z0-9].{3,99}" ng-disabled="order.status=='Completed'" />
                                <div ng-if="orderform.ordername.$dirty">
                                    <div>
                                        <span id="orderNameRequired" ng-show="orderform.ordername.$error.required">Required</span>
                                        <span id="orderNameFormat" ng-show="orderform.ordername.$error.pattern">Name must be at least 4 characters long and start with a letter or number and a maximum of 100 characerts</span>
                                    </div>
                                </div>
                            </td>
                            <td>&nbsp</td>
                            <td>Ship To</td>
                            <td>
                                <select name="ordershipTo" ng-model="order.shipTo" required ng-disabled="order.status=='Completed'">
                                    <option ng-repeat="item in data.shipLst" value="{{item.value}}" ng-selected="item.value==order.shipTo">{{item.text}}</option>
                                </select>
                            </td>
                        </tr>
                        <tr>
                            <td>Status</td>
                            <td>{{order.status}}</td>
                            <td>&nbsp</td>
                            <td>Due In Store</td>
                            <td>
                                <input name="orderdis" datetime-picker date-format="yyyy-MM-dd" date-only ng-model="order.dueInStoreDt" required ng-disabled="order.status=='Completed'" pattern="\d{4}\-((0[1-9])|(1[012]))\-(([0][1-9])|([12][0-9])|(3[01]))" />
                                <div ng-if="orderform.orderdis.$dirty">
                                    <div>
                                        <span id="orderDISRequired" ng-show="orderform.orderdis.$error.required">Required</span>
                                        <span id="orderDISFormat" ng-show="orderform.orderdis.$error.pattern">Date must be in the YYYY-MM-DD format</span>
                                    </div>
                                </div>
                            </td>
                        </tr>
                        <tr>
                            <td>Test</td>
                            <td>
                                <input type="checkbox" name="ordertest" ng-model="order.test" ng-true-value="true" ng-false-value="false" ng-disabled="order.status=='Completed'" />
                            </td>
                            <td>&nbsp</td>
                            <td>Est. Shipping</td>
                            <td>
                                <input name="orderestship" datetime-picker date-format="yyyy-MM-dd" date-only ng-model="order.estShipDt" ng-disabled="order.status=='Completed'" pattern="\d{4}\-((0[1-9])|(1[012]))\-(([0][1-9])|([12][0-9])|(3[01]))" />
                                <div ng-if="orderform.orderestship.$dirty">
                                    <div>
                                        <span id="orderESFormat" ng-show="orderform.orderestship.$error.pattern">Date must be in the YYYY-MM-DD format</span>
                                    </div>
                                </div>
                            </td>
                        </tr>
                    </table>
                    <span ng-show="order.test==true || order.status!='Completed'">
                        <input ng-show="!(order.isNew=='true') && (order.status=='Draft' || order.status=='Submitted')" id="orderUpdate" type="button" value="Update" ng-click="updateOrder()" />
                        <input ng-show="order.isNew=='true'" id="orderSave" type="button" value="Save" ng-click="saveOrder()" />
                        <span ng-show="order.status=='Draft' &&  !(order.isNew=='true')">&nbsp;<input id="orderSubmit" type="button" value="Submit" ng-click="submitOrder()" /></span>
                        <span ng-show="order.status=='Submitted'">&nbsp;<input id="orderReject" type="button" value="Reject" ng-click="rejectOrder()" /></span>
                        <span ng-show="order.status=='Submitted'">&nbsp;<input id="orderApprove" type="button" value="Approve" ng-click="approveOrder()" /></span>
                        <span ng-show="order.status=='Approved'">&nbsp;<input id="orderShip" type="button" value="Ship" ng-click="shipOrder()" /></span>
                        <span>&nbsp;<input id="orderDelete" type="button" value="Delete" ng-click="deleteOrder()" /></span>
                    </span>
                </div>
            </div>
...
```

The power of Angular starts with the <div ng-show="(order.name || order.isNew=='true')"> definition. The div will only show if the order has a name defined or it is flagged as new. In our Add case we have both set. This div encompass the rest of the template up to the detail definition of a sign. The order.isNew is needed in case the user removed the default 'New' text (which he should). I actually have to change the behavior to be a suggested value instead of the actual value since it is now available in HTML5.

We then have the div that contains the order detail elements. Once again we use ng-show to display it when we have selected an order, but didn't select a promotion or sign. Another way to see it is that we are not looking at the details of a promotion or a sign.

This is followed by the fields for order (Name, Due In Store, Ship To and Estimated Shipping) and associated model within our $scope (i.e. the order object). Note that to be able to easily test using Protractor each of the potential error messages have been provided with an ID. That way we can see if that element is visible or not during our tests. 

Another thing to point is that the 'status' of the field from an angular perspective is set on the field in the DOM. At first you would expect angular to use the model with something like $scope.order.name.$error.required or order.name.$error.required. When in fact you need to access it throught the form it is within. That is why you see the path orderform.ordername.$error.required when checking if there is an error on the field because it is required but empty. orderform is our form name, ordername is the field name and then angular adds his $error attribute to it.

After the fields are displayed, a set of buttons (Save, Update, Delete) are presented to the user according to the state of the application. The Save button is only shown if it is a new order (i.e. order.isNew is set to true). The Delete and Update buttons only shown if it is an existing order (i.e. order.isNew is not true)

To continue on our scenario of adding an Order, only the Save button is available, so we click on it and we should get pretty quickly a message telling us that we didn't enter all information, the order was saved or we encountered an error. The save button calls the $scope saveOrder function which is defined as:
```javascript
   // Saves an order. Note that from WS called, we only save the order information, not the underlying promotion and/or signs.
    $scope.saveOrder = function () {
        var fieldList = $scope.getOrderFieldLst();
        if ($scope.checkForInvalid(fieldList)) return false;
        $scope.sendMessage('');
        $http({
            method: 'POST',
            url: data.wsurl + '/Order',
            data: $scope.order
        }).then(function success(response) {
            $scope.sendMessage("Order saved!");
            $scope.order.isNew = 'false';
            $scope.order.id = response.data.id;
            $scope.clearFieldIndicators($scope.getOrderFieldLst());
        }, function errors(response) {
            $scope.sendMessage("Got errors saving order! " + response.status);
        });
    };
```
As you can see we first check to see if the fields are in an invalid state. The getOrederFieldLst() returns an array containing the form elements used by an order (Name, Due In Store, Ship To and Estimated Shipping). The checkForInvalid function is defined as:
```javascript
    // Show message if a field is invalid
    $scope.checkForInvalid=function(fieldList) {
        for (index in fieldList) {
            if (fieldList[index].$invalid) {
                $scope.sendMessage('At least one field is invalid. Please look for red or orange fields and adjust.')
                return true;
            }
        }
        return false;
    };
```

Since we are going to make an asynchronous call, we want to ensure that no messages are shown to the user from potentially having called something before. It makes it clear to the user that something is about to happen.

We then make the call to the web service to add the order and either receive a success response or an error. Upon success we want to use the appointed ID to our order, mark the order as no longer new (that would trigger that the button shown changes from Save to Update), clear all fields of any indicator (clear the states of the fields to a fresh start i.e. pristine) and finally tell the user that the order was saved. Note that the message is currently at the top and is not very user friendly. I should change the sendMessage() function an order template to instead show at the top and also popup a dialog for 5 second or something like that.

For those who have not played with Angular, when you change a value on a model, that value change will automatically trigger an evaluation on any html part it is bound to by the Angular framework. This is why change the $scope.order.isNew, automatically adjusts the buttons display without you having to specifically code for it other than putting proper ng-show on the element.

On error, we just display the error information we received to the user and good luck to him ;). The order is still not saved so is still new and therefore nothing is changed in the model.

Wait, what is that, since the order was saved successfully we now see an empty promotion list. Absolutely, we didn't want to start creating promotions without having an order id to associate with it. Now that we received the id, we can add promotions to that order. This is taken care of by the ng-hide (instead of show) using the order.isNew=='true' again. Man, that flag is useful.
##Order Update
We can now update the order and the code in the controller that is called by that button is. From a design choice, even if the order has promotions, the web service only save the order information and ignores the attached promotions.
```javascript
  // Updates an order. Note that from WS called, we only save the order information, not the underlying promotion and/or signs.
    $scope.updateOrder = function () {
        var fieldList = $scope.getOrderFieldLst();
        if ($scope.checkForInvalid(fieldList)) return false;
        $scope.sendMessage('');
        $http({
            method: 'PUT',
            url: data.wsurl + '/Order',
            data: $scope.order
        }).then(function success(response) {
            $scope.sendMessage("Order updated!");
            $scope.order.isNew = 'false';
            $scope.clearFieldIndicators($scope.getOrderFieldLst());
        }, function errors(response) {
            $scope.sendMessage("Got errors updating order! " + response.status);
        });
    };
```

You should be familiar enough by now to interpret the above. We check if all the order fields are valid and send the PUT request to the WS. Upon receiving a success we reset the fields to a pristine state and ensure the order is still flagged as not new as well as inform the user that the order update was successful.
Order Delete
Last function we can do on the order is to delete it. Here is the code of the function the button calls in the controller:
```javascript
  // Deletes an order and indicate that no promotion or signs were selected (i.e. restarting selections).
    $scope.deleteOrder = function () {
        $scope.sendMessage('');
        $http({
            method: 'DELETE',
            url: data.wsurl + '/Order',
            headers: {
                'Content-Type': 'application/json',
                'Accept': 'application/json, text/plain'
            },
            data: $scope.order
        }).then(function success(response) {
            $scope.sendMessage("Order deleted!");
            var index = $scope.orders.indexOf($scope.order);
            $scope.orders.splice(index, 1);
            $scope.order = {};
            $scope.promotion = {};
            $scope.sign = {};
            $scope.clearFieldIndicators($scope.getOrderFieldLst());
        }, function errors(response) {
            $scope.sendMessage("Got errors deleting order! " + response.statusText);
        });
    };
```

This one is a bit more involved. On success we have to match our model to what the WS/database has done. We remove the order from the list of orders we maintain and indicate to the system that we don't have an order selected anymore and therefore don't have a promotion or sign selected either. To be nice we also reset the state of order fields to pristine.
Order list and selection
Now that we created an order and was zealous and created one or many more, we can pick and choose which order we want to see and update or add promotions to. This is done by simply clicking on the order row. The template code is:
```html
            <div class="table-wrapper">
                <table id="orderList">
                    <caption class="section">Orders</caption>
                    <thead>
                        <tr width="100%">
                            <th width="5%">&nbsp;</th>
                            <th width="8%">Id</th>
                            <th width="30%">Name</th>
                            <th width="7%">Status</th>
                            <th width="5%">Test</th>
                            <th width="15%">Due In Store</th>
                            <th width="30%">
                                <span>Ship To</span><span class="major">&nbsp;</span><span><a href="" id="addOrderButton" ng-click="addOrder()" class="col-sm-4 button small">Add</a></span>
                            </th>
                        </tr>
                    </thead>
                    <tbody>
                        <tr ng-repeat="ord in orders">
                            <td ng-click="selectOrder(ord)" ng-show="ord.id==order.id" class="align-left">&#9654;</td>
                            <td ng-click="selectOrder(ord)" ng-hide="ord.id==order.id" class="align-left">&nbsp;</td>
                            <td ng-click="selectOrder(ord)" class="align-left">{{ord.id}}</td>
                            <td ng-click="selectOrder(ord)" class="align-left">{{ord.name}}</td>
                            <td ng-click="selectOrder(ord)" class="align-left">{{ord.status}}</td>
                            <td ng-click="selectOrder(ord)" class="align-left">{{ord.test}}</td>
                            <td ng-click="selectOrder(ord)" class="align-left">{{ord.dueInStoreDt}}</td>
                            <td ng-click="selectOrder(ord)" class="align-left">{{getShipText(ord.shipTo)}}</td>
                        </tr>
                    </tbody>
                </table>
            </div>
```

We use the ng-repeat loop system of Angular to create the list. I also wanted to provide a visual indicator to the user of what row was selected. I decided to show a pointing triangle on the selected row instead of playing with background colors which can something distract the user or create problem for someone color blind. I probably should do both :). This is done with the ng-show/ng-hide using the same expression to evaluate to ensure only one option will be displayed. Basically if the order I'm displaying (ord) has the same id as the order selected as per the order object in the $scope, I show the triangle otherwise I show a space.

You also notice that upon clicking on any of the row cells, I call selectOrder with the order object used by the row. The $scope function called is defined as:
```javascript
  // Select the order, grab order information from WS and indicate that no promotion or signs were selected (i.e. restarting selections).
    $scope.selectOrder = function (selectedOrder) {
        $scope.order = selectedOrder;
        $scope.promotion = {};
        $scope.sign = {};
        $scope.sendMessage('');
        if (!(selectedOrder.isNew && selectedOrder.isNew=='true')) {
            $http({
                method: 'GET',
                url: data.wsurl + '/Order/GetWithPromo?id=' + $scope.order.id
            }).then(function success(response) {
                $scope.order = response.data;
                $scope.order.isNew = 'false';
                $scope.sendMessage('');
                var index = $scope.orders.indexOf(selectedOrder);
                $scope.orders[index] = $scope.order;
                $scope.clearFieldIndicators($scope.getOrderFieldLst());
            }, function errors(response) {
                $scope.sendMessage("Got errors fetching orders!" + response.status);
            });
        }
    };
```

We tell the system that we now have an order selected ($scope.order = selectedOrder) and make sure it doesn't think a promotion or sign was also selected for that order. Once again since the user did an action, we clear any previous messages displayed to him.

We only want to get the selectedOrder information including its list of promotion if it's not a new order (i.e. we are not doing a Add Order). Upon receiving the order information from the WS, we want to re-synch our model and are therefore resetting that order in the array with the one we received. Once again we clear any indicators for the order fields as the user might want to update it. He might also not do any update and click on one of the promotions.
##Promotion
We now have promotions definition available. I won't go through the code here because it's pretty much a repeat of what was described for Order with different fields. The other difference is that the list of promotion is taken from $scope.order.promotions instead of order which was from $scope.orders. The selected promotion is represented by $scope.promotion instead of $scope.order. It has the same behavior of not showing the list of signs associated with the promotion if we are creating a new promotion. The same Add, Save, Update and Delete buttons are provided with similar rules for showing or not the button.
##Sign
Sign repeats the behavior but is the leaf so no more list associated to the object.

It does use the AngularJS equivalent of the bootstrap multiselect dropdown. You will want to read their [documentation](https://github.com/dotansimha/angularjs-dropdown-multiselect) to decipher what is done there.

[Next Testing](../wiki/testing)