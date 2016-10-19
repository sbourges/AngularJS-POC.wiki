Design
Following AngularJS philosophy we want each module to stay on one page and have the information without extra clicks. I'm not a graphic artist and used [HTML5Up](http://html5up.net) to get pleasing look for the application.

We are only doing the home and order module. The other links in the navigation bar just brings back to home. User and company is hard coded to reduce the scope of the demo to something manageable and easily understood. The feel of the page should be something like:
![Page flows](https://drive.google.com/uc?export=download&id=0BwiuGlZ9rT-bZmZyUnpxdm1FUTg)

The general concept for order is that you present the user with a list of items at the level he is looking at with the option to add an item. Once he selects an item he is shown the details of that item as well as a list of his children if any (with again the option to add an item to that list). If a parent was showing details, that parent detail is hidden to reduce space used (may be a user option?). 

So in our case he sees the list of orders. He can add an order or select an order. Once he add/select an order he is shown the details of the order and the list of promotions for that order. 

He can add a promotion or select a promotion. Once he add/select a promotion he is shown the detail of that promotion and the list of signs within that promotion. The order details are hidden but the user should have a visual clue in the list of which order is selected for the promotion.

He can add a sign or select a sign. Once he add/select a sign he is shown the detail of that sign. The promotion details are hidden but the user should have a visual clue in the list of which promotion is selected for the sign.

During design, we acknowledge that the users (especially internal users) sometimes want to create a 'test' order that shouldn't be actually processed. A 'test' indicator is therefore added to the order to account for that need.

[Next Implementation](../wiki/Implementation)