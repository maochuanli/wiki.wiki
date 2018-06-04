> https://www.w3schools.com/jsref/jsref_replace.asp | W3C School

```javascript
var str = "Microsoft Visit Microsoft!";
var res = str.replace("Microsoft", "W3Schools");
```

The above code can only replace the first occurrence in the str object. To replace all occurrences, use:
```javascript
var str = "Mr Blue has a blue house and a blue car";
var res = str.replace(/blue/g, "red");
```
```javascript
//Perform a global, case-insensitive replacement:
var str = "Mr Blue has a blue house and a blue car";
var res = str.replace(/blue/gi, "red"); 
```

```javascript
//Using a function to return the replacement text:
var str = "Mr Blue has a blue house and a blue car";
var res = str.replace(/blue|house|car/gi, function (x) {
    return x.toUpperCase();
});
```
