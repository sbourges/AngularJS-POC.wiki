Switching your mind to pure javascript and a single page application took a little bit of adaptation. Once I had the concept firmly in place and took the time to go through the excellent documentation on the AngularJS official site, it became easy. 

I actually really like creating an application using that AngularJS/WS combination. Having said that debugging becomes a question of having the proper tools in your browser. I haven't used it on a mobile phone or tablet either so not sure about performance there, but for this simple demo it shouldn't be a problem. What if you have extensive forms with over 50 fields that Angular is tracking. What would be the performance on a mid to low end smartphone? That would be the my main concern on that type of web application.

I haven't use Karma for unit testing the AngularJS modules, but I did use Protractor as an end to end testing tool. It did force me to add a few id within elements to make things easier, but overall was very easy to learn and I was able to do pretty much anything I wanted to simulate as a user. I didn't try the multiple browser or multiple user feature so can't comment much other then it is provided which in our day and age is a must.

The debugging was challenging at first. Once I discovered all the information available on the Chrome 'Developer Tools' as well as using console.log within the js code, things got easier. One thing to keep in mind is that most commands in AngularJS returns a promise. Therefore to debug would would need to do something like:
```javascript
field.getText().then(function success(val) {
    console.log('Value of field is:'+val);
});
```
From an architecture and maintenance perspective the only thing I don't like is that you need to define your model in two places compared to a jsp/servlet or .NET ASP. The drawback is compensated by being truly service oriented as I could change my .NET WS to a Java one without changing a stitch of code for the front end as long as the URL hasn't change.
