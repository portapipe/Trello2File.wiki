Welcome to the Trello2File wiki!
Here you can find lots of example on how to do lots of stuff.
Let's start with some basics.

## Generate the files you need
This simple line, when called in a browser, generate all the files you have specified in the trello2file.php top lines:
```js
var url = "http://yourserver.com/trello2file.php";
```

## Get the json file content
The url is the same as above, just add the file you want to get.
This line will show the json file 'jsons/fileName.json' generated from the url above:
```js
var url = "http://yourserver.com/trello2file.php?file=fileName";
```
##JSONP
### Trouble with ionic/cordova/monaca/cross-domain?
For security reason some rules are changed in the last years. Now we can't make simple calls in few lines without have to fight against the cross-domain error, BUT there is a way to make it works! JSONP!
You can include `<script>` stuff, right? Well JSONP acts like a javascript file, so it's ok for your scripts. How it works? Your JSON string will be closed into a function (our callback passed in the url) and return a real javascript function call. It's simpler than it looks. Let's see:
```js
var url = "http://yourserver.com/trello2file.php?file=fileName&callback=sayHiInConsoleWithData";
var sayHiInConsoleWithData = function(data){
  console.log("HI! Your data? Sure!");
  console.log(data);
}
```

### With jQuery
The '?' as callback is needed for jQuery to threat the file as a JSONP file:
```js
$.getJSON("http://yourserver.com/trello2file.php?file=Menu&callback=?",
{
  format: "json"
},
function(data) {
    console.log(data);
});
```

### With AngularJS
Using the built-in $http tool (don't forget to add it to your controller!)
```js
$http.jsonp('http://yourserver.com/trello2file.php?file=Menu&callback=JSON_CALLBACK').success(function(data){
    $scope.menu = data;
    console.log(data)
});
```