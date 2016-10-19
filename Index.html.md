That is the only page the web server will be delivering using standard http(s). The rest will be called using xhtml from the AngularJS calls you will be making.
```html
<!DOCTYPE HTML>
<!--
    Stellar by HTML5 UP
    html5up.net | @ajlkn
    Free for personal and commercial use under the CCA 3.0 license (html5up.net/license)
-->
<html>
<head>
    <title>Order Manager</title>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <script src="http://ajax.googleapis.com/ajax/libs/angularjs/1.5.5/angular.min.js"></script>
    <script src="http://ajax.googleapis.com/ajax/libs/angularjs/1.5.5/angular-route.min.js"></script>
    <script src="/app/lodash/lodash.js"></script>
    <script src="/app/angularjs-datetime-picker.min.js"></script>
    <script src="/app/angularjs-dropdown-multiselect.min.js"></script>
    <link rel="stylesheet" href="/assets/css/main.css" />
    <link rel="stylesheet" href="/assets/css/angularjs-datetime-picker.css" />
    <!--[if lte IE 9]><link rel="stylesheet" href="/assets/css/ie9.css" /><![endif]-->
    <script src="/app/poc.module.js"></script>
    <script src="/app/order/order.view.js"></script>
    <script src="/app/home/home.view.js"></script>
</head>
<body ng-app="pocApp">

    <!-- Wrapper -->
    <div id="wrapper">

        <!-- Header -->
        <header id="header" class="alt">
            <label><strong>Sign Orders</strong><small align="right">We provide the signs of your success!</small></label>
        </header>

        <!-- Nav -->
        <nav id="nav">
            <ul>
                <li><a href='/#!/home' class="active">Dashboard</a></li>
                <li><a href='/#!/order'>Order</a></li>
                <li><a href='/#!/reports'>Reports</a></li>
                <li><a href='/#!/support'>Support</a></li>
            </ul>
        </nav>
        <div ng-view></div>

        <!-- Footer -->
        <footer id="footer">
            <span style="width:100%;text-align:center">
                <span>&copy;St&eacute;phan Bourges. All rights reserved. Design from <a href="https://html5up.net">HTML5 UP</a>.</span>
            </span>
        </footer>
    </div>
</body>
</html>
```			
You have the usual imports in the head section. Note that in my case I imported the angularjs module from the google web site and the rest from our website. This includes all the modules I created plus the module I used (angularjs-datetime-picker.min.js and angularjs-dropdown-multiselect.min.js) and any related stylesheets to those module in addition to the one provided and adapted from HTML5Up.

Page has a simple layout. I didn't go into anything fancy. A space for the company name and logo as well as marketing catch phrase of the day. This is followed by the navigation bar at the top (<nav> tag). The style sheet has a "nav ul" style that makes the list show horizontally without any dots so that it looks nice.

We have the famous `<div ng-view></div>` line where all the Angular magic starts. It will use the default template and associated view/controller to display the content within that div.

Finally the page will have a footer with some copyright and whatever else you want to put at the end of the page.

By putting the navigation and footer within the index.html I don't need to specify them within the angular template. Drawback is that I don't have visibility of them in angular and therefore they stay static. This is fine for this demo, but make sure it's fine for your application as we often have menu option removed depending on the user permissions. In that case I would probably create a service that generates the menu according to what module it is representing and the user permissions.

[Next Main Module](../wiki/main-module)