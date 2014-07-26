### IE 8 - window.location.origin
Reference: [A FIX FOR WINDOW.LOCATION.ORIGIN IN INTERNET EXPLORER](http://tosbourn.com/a-fix-for-window-location-origin-in-internet-explorer/)

```JS
if (!window.location.origin) {
  window.location.origin = window.location.protocol + "//" 
  + window.location.hostname + (window.location.port ? ':' 
  + window.location.port: '');
}
```


### Safari JavaScript date problem
Reference: [Date parsing in javascript is different between safari and chrome](http://stackoverflow.com/questions/6427204/date-parsing-in-javascript-is-different-between-safari-and-chrome)

The approach below will work with all major browser including Safari.
```JS
var inputDateString = '2014-07-14T00:14:23';
var timeArray = inputDateString.split(/[^0-9]/);
var timeArray = new Date(timeArray[0], timeArray[1] - 1, timeArray[2], 
timeArray[3], timeArray[4], timeArray[5]);
```
To create the date format string as above (using PHP):
```PHP
(new DateTime)->format('Y-m-d H:i:s');
(new DateTime)->format('Y-m-d\TH:i:s'); // works for Safari
```


### Ensure the page is ready to be manipulated (jQuery)
```
<script type="text/javascript">
    $( document ).ready(function() {
        console.log( "ready!" );
    });
</script>
```
Shorthand for $( document ).ready():
```
$(function() {
    console.log( "ready!" );
});
```
reference: [Learn jQuery](http://learn.jquery.com/using-jquery-core/document-ready/)