I only used Protactor for end to end testing. The synthax is from Jasmine and adds functionality for Angular application on top of Jasmine. Check the AngularJS guide and link to Protractor Git repository to learn more.

The first thing to point out is the creation of a module with utility function that can be shared with specs. Here is the code:
```javascript
var Utilities=function() {
    this.setCheckbox = function (fieldModel, val) {
        fieldModel.isSelected().then(function checked(checked) {
            if ((val && checked) || (!val && !checked)) {
                //Already to proper value.
            } else {
                fieldModel.click();
            }
        });
    };
    this.setSelectedValue = function (fieldModel, value) {
        fieldModel.click();
        fieldModel.all(by.css('option[value="' + value + '"]')).click();
        //fieldModel.$('[value="' + stype + '"]').click();
    };
    this.setSelectedText = function (fieldModel, text) {
        fieldModel.click();
        fieldModel.all(by.cssContainingText('option', text)).click();
    };
    this.getSelectedValue = function (fieldModel) {
        return fieldModel.$('option:checked').getValue();
    }
    this.checkErrorIsPresent = function (id, expected) {
        var msg = element(by.id(id));
        if (expected == true) {
            expect(msg.isDisplayed()).toBe(true);
        } else {
            expect(msg.isDisplayed()).toBe(false);
        }
    };
};
module.exports = Utilities;
```
It provides the ability to easily manage selects, set checkboxes and most importantly verify if a certain element is visible or not. I use the visibility one for checking if an error for a field is shown or not.

This is how to import it in your spec (standard way of importing modules in javascript)
```javascript
var Utilities = require('./utilities.js');
var OrderPage = require('./pages/order-page.js');

describe('order page tests', function () {
    var util = new Utilities();
    var orderp = new OrderPage();
    it('check order field validations from Add', function () {
    …
    }
    …
}
```
I did follow the best practice guideline and used a separate module to define and encapsulate the page elements. See their documentation for more information. The following is an example of what a test looks like
```javascript
   it('check order field validations from Add', function () {
        orderp.get();
        orderp.getAddOrderButton().click();
        expect(orderp.getOrderName().getCssValue('border-color')).toBe('rgb(255, 165, 0)'); // Orange from required and invalid
        expect(orderp.getOrderDIS().getCssValue('border-color')).toBe('rgb(255, 165, 0)'); // Orange from required and invalid
        expect(orderp.getOrderShipTo().getCssValue('border-color')).toBe('rgb(255, 165, 0)'); // Orange from required and invalid

        // Order Name Field validations
        orderp.setOrderName('');
        util.checkErrorIsPresent('orderNameRequired', true); // Required
        orderp.setOrderName('Ab');
        util.checkErrorIsPresent('orderNameFormat', true); // Too small
        util.checkErrorIsPresent('orderNameRequired', false);
        orderp.setOrderName('Abc');
        util.checkErrorIsPresent('orderNameFormat', true); // Too small
        orderp.setOrderName('Abcd');
        util.checkErrorIsPresent('orderNameFormat', false); // Valid
        orderp.setOrderName('1bcdef');
        util.checkErrorIsPresent('orderNameFormat', false); // Valid
        util.checkErrorIsPresent('orderNameRequired', false);
        orderp.setOrderName('~Abcdef');
        util.checkErrorIsPresent('orderNameFormat', true); // Doesn't start with a letter or number
        orderp.setOrderName('0123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789');
        util.checkErrorIsPresent('orderNameFormat', false); // 100 character is ok, max is 100
        orderp.setOrderName('01234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890');
        util.checkErrorIsPresent('orderNameFormat', true); // 101 character is not ok, max is 100
        ...
}
```

[Next Final Impressions](../wiki/final-impressions)