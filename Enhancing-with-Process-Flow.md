Once I had the base order definition in place, as a second phase I had the process flow to implement. This helped me figure out how this technology allows for growth and changes.

First thing to do was to add a 'Status' field to the Order and Sign. Adding to the database, WebService, html template and js view was pretty easy.

Then adding the rules on what button to show/hide according to order status and/or sign status wasn't hard. This forced me to re-arrange the way buttons were displayed into something a bit more manageable since now I had specific ng-show or ng-hide for each buttons.

Finally implementing the js view to handle the new buttons and make proper calls to the web service. Updating the WebService behind each new buttons. Updating any existing web service to account for the new field.

Now that the flow was working, added necessary test scenarios to the end to end testing cases. This was what took most of the time. Note that I built test cases as I was implementing buttons so that I didn't do too much manual testing. I had to use the trick of sending a debug message once a promise was completed i.e.
```javascript
field.getText().then(function success(val) {
    console.log('Value of field is:'+val);
});
```

Another thing I took time to figure out how to best implement is on getting a count of existing orders before the test starts so that I can select proper order during the tests. I couldn't find any better approach then:
```javascript
   it('full order creation and selection test', function () {
        orderp.get();
        orderp.getOrderRows().count().then(function success(orderCount) {

            // Create first Order
            orderp.getAddOrderButton().click();
            orderp.setOrderName('1Test1Order');
            orderp.setOrderTest('true');
            orderp.setOrderDIS('2016-10-01'); // Probably should use JS to get current date+10 days.
            orderp.setOrderShipTo('Store'); // This represents Store since it uses value, not the text displayed.
            orderp.getSaveOrderButton().click();
...
        });
   }
```

As you can see, you need to continue your test as part of the function that completes the promise. I could see the above becoming a nightmare to follow if the test needs lots of counts or results from a promise like count.