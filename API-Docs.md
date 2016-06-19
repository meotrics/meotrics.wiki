This document provides detail information about how your site can interact with Meotrics server. The first part of the document describles API for Javascript Client, the second part will describes API for HTTP client.

Note that traditional websites like blog, ecommerce, ... for simplicity, should only use Javascript API, HTTP API is for other platforms that required advanced tracking features.

Both API let you store a new action from your vistor, specific action is from specific user or from new anonymous visitor.

To see list of all action, please go to [https://app.meotrics.com/actiontype/appname](https://app.meotrics.com/actiontype/appname), replace appname with your appid.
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
| actiontype (*) |  Code string of action type. For  example `pageview`, `purchase`, `register`, ... To see all defined action types in your site, please go to [action type manager](https://app.meotrics.com/{appid}/actiontype) |
| data |  the data you want to keep track for later analysis process, for example, `productid`, `productname`.Meotrics has already included `url`, `timestampt`, `language`, `ip address`, `location`, `operating system`, `browser`, `device type` and `device name`. You only have to specific infomation which belong to the action itself. For examples: `{title: "Mainpage"}` or `{productname: "iPhone4", quantity: 2, price: 20}`. Note that `title`, `productname`, `quantity`, `price` are code names of properties, see [action type manager](http://app.meotrics.com/{appid}/actiontype)|

### Example
Calling
```js
mt.track("register", {userid: "hv218"});
```
will track a register action for user id `hv218`.

Calling
```js
mt.track("purchase", {productname: "iPhone5", price: 500});
```
will track a purchase action, product that is purchased is `iphone5`, price is `300`. The person who did the action is already include in tracked data automatically.

In real life situation, the calling code will look more like this
```php
mt.track("purchase", {productname: "<?php $productname ?>", price: <?=$productprice ?>);
```
`$productname` and `$productprice` will be replace by the real value automatically by your PHP interpreter. You don't have to type the calling code for every product purchase or every person sign up.
 
## Identiy an person
You can anytime, attach the current anonymous session to already existed user or provide more detail information about the user by using mt.info
```js
mt.info(userid);
```
*Generally, you should call this function right after user has logged in or sign up*

Calling
```js
mt.info({userid: "hv218", name: "Sea Cloud", age: 21, gender: "female"});
```
will give person whose UserID is "hv218" name "Sea Cloud", age 21 and gender female. After calling mt.info, person's information will be available in segmentation reports.
## Clear the session
After a person has logged out, in order to tell meotrics that all the following actions is not done by the person. `mt.clear()` should be called explicitly.

# HTTP API
Alternatively, you can also use HTTP to interact with Meotrics. The server will respond with a 200 OK status if the request is processed successfully.

Each user in your site will have an meotrics identify number, called `mtid` (ex: `57565e5976956c1939a23d00`). A visitor can be identified by `mtid` or `userid` (the userid of visitor in you site database).

In order for meotrics server to recognize a returning visitor, _either_ `mtid` or `userid` of the visitor must be included in every request cause by the visitor. For examples

Assume that mtid of userid `hv218` is `1234` then both following requests have same effect:
```
http://api.meotrics.com/appid/track?_mtid=1234&_typeid=purchase&productname=Son+Moi-BLine
```
or
```sql
http://api.meotrics.com/appid/track?userid=hv218&_typeid=purchase&productname=Son+Moi-BLine
```

You can lately attach mtid for userid by calling
```sql
http://api.meotrics.com/appid/info?userid=hv218&_mtid=1234
```
This tell meotrics to move all actions done by visitor has `mtid` 1234 to user `hv218`

_If parameter `_mtid` is omitted, meotrics server treat request as it's caused by a new visitor, the server will return a new mtid for the visitor. All following request made by this visitor, should include that `_mtid`_

You can get new `mtid` for anonymous visitor by call `http://api.meotrics.com/appid/info`, meotrics server will allocate new id for the visitor, if success, you will receive a 200 respone with content like `"57565e5976956c1939a23d00"` (try it yourself now by typing the address in you browser). The site itself, must manually maintain list of mtid, generally, this is done by using cookie.

## Record an action
```sql
POST //api.meotrics.com/{appid}/track?_typeid=type&value=val
```
### Parameters
| Parameter | Description |
|----|----|
|{appid} (*) | Your site codename, for example `meotrics`, `speedyapply`|
|userid | UserID of person did the action _in your internal site`. For example: `hv218`, `146`, ... For anonymous visitor, you can just omit the parameter |
|_typeid (*) | Code of the action type. For example: `purchase`, `pageview`, `register`, `like`, `rate` |
|_ref |	Referrer to the website, for examples [http://google.com/search](http://google.com/search), [http://facebook.com](http://facebook.com) |
| _scr | A string represent the client screen resolution. For examples: `1024x768`, `1366x768`
| _url | The URL string in browser address bar. For example: `http://example.com?utm_source=43#section1`
|Actiontype  list of *properties codes* and *its values* (not properties display name), for example: `amountquantity`, `productid`, `productname`. Note: this parameter have no leading underscore (\_). In order to display in a report, its must exactly match the properties code defined along side with the action type. See defined action type in [http://app.meotrics.com/actiontype](http://app.meotrics.com/actiontype) | Property values|

### Example
```
http://api.meotrics.com/appid/track?userid=hv218&_type=purchase&productname=Son+Moi-BLine&amount=500&quantity=2&sreenres=600x400
```
This record that user `hv218` in your site have purchased product `Son Moi BLine` with amount is `500`, quantity is `2`, her screen resolution is `600x400`.

```
http://api.meotrics.com/23D4EF7A1/track?_type=register&userid=Panda
```

This record that user `Panda` has registered into your app.

## Provide person's information
Whenever user provide his/her information, you can store it to the tracking data using the following API
```sql
POST //api.meotrics.com/{appid}/info
```
### Parameters
| Parameter | Description |
|-----|-----|
| appid (*) | Your API key, for example: `speedyapp`|
|_mtid	| mtid of an anonymous user, _you can ommit this parameter if userid is presented_. For anonymous visitor, call [http://meotrics.com/appid/info](http://meotrics.com/appid/info) to get new `mtid` |
| userid (*) |	UserID of person did the action. Example: `hv218`. |
| Person's properties, for example: `age`, `name`, `gender` | Property values |
### Example
```sql
http://api.meotrics.com/appid/info?userid=43&name=Sea+CLoud&age=5&gender=female
```
or 
```
http://api.meotrics.com/appid/info?_mtid=2345&name=Sea+CLoud&age=5&gender=female
```
will tell Meotrics server that anonymous user which mtid is 2345 (or userid 43) has name "Sea Cloud", age 5 and gender "female"