I wanted something related to the company I was working for, so I went with the sign ordering system. To make sure I don't take too much time developing this, I removed a lot of the fields keeping only some to try different type of HTML inputs:checkbox,  textfield (number, date, etc.), textarea and selects.

I also skip the login/authentication part of it. I know it's a big and essential part of any applications, but I did implement it in my earlier effort with AngularJS (albit in a simplistic way) and just didn't see the need to re-implement since the goal is to progress in mastering the framework and sharing the impression I have of the technology.

The process to order a sign is hierarchical. You create the 'root' entity that we will call an Order. The order might represent multiple 'Promotion' going on in the stores. Each 'Promotion' can have one or more 'Sign' to depict the promotion. The sign is the product that is shipped to the customer. It can be shipped to HQ, the division office, the regional office or the store itself.   

The flow is to create the order who is in "Draft" status. Once created, the order is "Submitted" for approval. It is then "Approved" or "Rejected". Once "Approved" it is "Pending" completion. Each sign can be "Completed" separately and then "Shipped" separately or "Shipped" with others at the Order level (i.e. all signs within the orders that are completed are shipped).

We leave the complexity of back-order, re-order, inventory order and so on.
##Order
An order has the following elements:
- A name provided by the client. The name needs to start with a number of letter and has at least 4 characters and a maximum of 100 characters. It is a required field.
- A status indicating the state of the order. Status can be: In Draft, Submitted, Approved, Completed and Shipped.
- When is the order due in store. Represented as a date in the YYYY-MM-DD format. It is a required field.
- Where to ship the sign. The user can select among the following choices: HQ, Division, Region and Store. It is a required field.
- When the system estimates it will be shipped. Represented as a date in the YYYY-MM-DD format. It is an optional field.
- One or more Promotion attached to it.

The user needs to be able to create a new order, view, update and delete existing ones.
##Promotion
A promotion has the following elements:
- A promotion text. The text needs to start with a number of letter and has at least 4 characters and a maximum of 500 characters. It is a required field. 
- When is the order due in store. Represented as a date in the YYYY-MM-DD format. This would override the value found in the Order for that promotion.
- Where to ship the sign. The user can select among the following choices: HQ, Division, Region and Store. This would override the value found in the Order for that promotion.
- Notes. A maximum of 4000 characters. After that, nobody reads it anyway ;).

##Sign
A sign has the following elements:
-    One of the following pre-defined type of sign: Banner, Dangler, Insert Sign Only, Pump Topper, Translite, Window Banner Sml, Window Banner Med, Window Banner Lrg. It is a required field.
- A status indicating the state of the order. Status can be: In Draft, Submitted, Worked On, Completed and Shipped.
- Sign width and height. Need to be a positive integer or a positive decimal with a precision of maximum 3 digits. Number can't be greater than 999.999 and can't be zero. They are required field.
- Where to ship the sign. The user can select among the following choices: HQ, Division, Region and Store. This would override the value found in the Order or Promotion for that sign.
- What stock to use among the following options. It is a required field.
  * .002X48X54 CLR VISION STATIC CLING
  *  .002X48X54 WHT VISION STATIC CLING
  *  .012 X 24 X 37 RECEPTIVE MAGNET SHEET
  *  .012 X 25 X 37 WHITE ABS SMOOTH/MATTE
  *  .012X24X37 RECEPTIVE MAGNET SHEET
  *  .040 X 48 X 144 AL SHEET WHITE/WHITE
  *  .040 X 50 X 98 TRANSLUCENT WHITE STYRENE
  *  .060 48X96 CLR POLYCARBONATE PC SM
- Notes. A maximum of 4000 characters.

[Next Design](../wiki/Design)