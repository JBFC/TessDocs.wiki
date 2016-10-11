## :white_check_mark: Event Package Alert
The entire alert block will link to the Package page.
````
<a href="http://shop.burnsfilmcenter.org/single/SelectSeating.aspx?p=[INSERT PACKAGE ID HERE]" class="alert alert-danger" style="display: block;">
    <i class="fa fa-2x fa-glass"></i>&nbsp;
    <span class="h4"> Join us for an exclusive reception, meet the chef, and enjoy his tasting menu custom-crafted for the JBFC. Purchase packages here. </span>
</a>
````

## :x: Priority Purchase Alert (no upsell)
The entire alert block will link to the Login page. On a successful login, the user will be redirected back to the current Select Seating page (or whatever page is inserted after "returnUrl=" in the link.
````
<a href="https://shop.burnsfilmcenter.org/account/login.aspx?returnUrl=[INSERT TNEW TARGET URL HERE]" class="alert alert-danger" style="display: block;">
	<i class="fa fa-2x fa-exclamation-triangle"></i>&nbsp;
	<span class="h4">This event is available for Priority Purchase members only! Click here to log in with!</span>
</a>
````

## :x: Priority Purchase Alert (with upsell)
The entire alert block will link to the Login page. On a successful login, the user will be redirected back to the current Select Seating page (or whatever page is inserted after "returnUrl=" in the link.
````
<div class="alert alert-danger">
	<i class="fa fa-2x fa-exclamation-triangle"></i>&nbsp;
	<span class="h4">This event is available for Priority Purchase members only! <a href="href="https://shop.burnsfilmcenter.org/account/login.aspx?returnUrl=[INSERT TNEW TARGET URL HERE]">Click here to log in!</a></span>
    <span class="h5">Want first access to all the hottest events? <a href="#">Check out our memberships</a> with Priority Purchase, and you'll never miss out!</span>
</div>
````