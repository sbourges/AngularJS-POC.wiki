I followed the spirit of the AngularJS developer guide. I created html templates and js views for each module with a main module at the root. The applications uses a single page (index.html). I use Protractor for my end to end testing following best practice there also. I use the google URL to get angularjs into the page. 

Where I deviated was that I'm not using Karma. I should have and will look into implementing some tests using that framework. Just need to understand better the injection and mocking system. It will be after the fact so I won't be able to judge the benefits short terms. Any unit testing provides benefits long term if not abused (i.e. creating automated unit testing for the sake of creating automated unit testing).

We do not have authentication so the system is hard coding that the customer id is 1 when making calls to the supporting web service.

##Directory Layout
The layout follows the guideline by having the AngularJS application under one folder (app). That folder has a folder for each module for the application (home and order in this case). Each module folder contains the view and the template.

![Page flows](https://drive.google.com/uc?export=download&id=0BwiuGlZ9rT-bTW9YNV9KSDJ3OGs)

Depending on your preferences, you can put dependencies in a folder, but for this demo I only had one so I left it at the root of the app. You will be probably using npm or such dependency management tool, so I would follow best practice of the tool. It's just a question of changing URL and for a full application I would put them in a folder even if one as it will evolve and may end up with a lot of them.

##Dependencies
I'm using the angularjs-dropdown-multiselect and therefore you will need to install lodash.js. Current code puts it under /app/lodash as I got errors trying to use CDN and didn't have time to look into making it work.

[Next Index.html](../wiki/index.html)
