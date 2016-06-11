This document provides detail information about how your site can interact with Meotrics server. The first part of the document describles API for Javascript Client, the second part will describes API for HTTP client.

Note that traditional websites like blog, ecommerce, … for simplicity, should only use Javascript API, HTTP API is for other platforms that required advanced tracking features.

# JAVASCRIPT API
Javascript API is the simplest and easiest way to send data from your site to Meotrics server.

Note: This API is used for client-side (browser-side) javascript **only** and only works after you correctly setup meotrics tracking script on your site (for more information, see Setting up meotrics tracking script). The tracking code is look like

```html
<!--BEGIN MEOTRICS TRACKING CODE -->
<link href="//api.meotrics.com/$APPID$" rel="stylesheet" type="text/css"/>
<script>var mt={appid:'$APPID$'}</script>
<script id="mt$APPID$" src="//meotrics.com/mttrack.js"></script>
<script src="//meotrics.com/mtend.js" defer async="true"></script>
<!--END MEOTRICS TRACKING CODE -->
```

## Record an action
To record an action, all you need is call `mt.track("actiontype", data);`

`mt` is a global variable defined by Meotrics tracking script, track is name of the function to send data to Meotrics server.

### Parameters
| Parameter |      Descrioption| 
|----------|-------------|
| actiontype (*) |  Code string of action type. For  example `pageview`, `purchase`, `signup`, ... To see all defined action types in your site, please go to [action type manager](https://app.meotrics.com/{appid}/actiontype) |
| data |  the data you want to keep track for later analysis process, for example, `productid`, `productname`.Meotrics has already included `url`, `timestampt`, `language`, `ip address`, `location`, `operating system`, `browser`, `device type` and `device name`. You only have to specific infomation which belong to the action itself. For examples: `{title: "Mainpage"}` or `{productname: "iPhone4", quantity: 2, price: 20}`. Note that `title`, `productname`, `quantity`, `price` are code names of properties, see [action type manager](http://app.meotrics.com/{appid}/actiontype)|

### Example
Calling
```js
mt.track("signup", {name: "Sea Cloud", age: 21, gender: Female});
```
will track a signup action for user named "Sea Cloud".

Calling
```js
mt.track("signup", {productname: "iPhone5", price: 500});
```
will track a purchase action, product that is purchased is "iphone5", price is 300. The person who did the action is already include in tracked data automatically.

In real life situation, the calling code will look more like this
```php
mt.track("signup", {productname: "<?php $productname ?>", price: <?=$productprice ?>);
```
`$productname` and `$productprice` will be replace by the real value automatically by your PHP interpreter. You don't have to type the calling code for every product purchase or every person sign up.
 
## Identiy an person
You can anytime, attach the current anonymous session to already existed user or provide more detail information about the user by using mt.info
```js
mt.info(userid);
```
Generally, you call this function right after user has logged in

Calling
```js
mt.info({userid: "hv218", name: "Sea Cloud", age: 21, gender: "female"});
```
will give person whose UserID is "hv218" name "Sea Cloud", age 21 and gender female. After calling mt.info, person's information will be available in segmentation reports.
## Clear the session
After a person has logged out, in order to tell meotrics that all the following actions is not done by the person. `mt.clear()` should be called explicitly.
