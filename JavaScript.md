### Safari JavaScript date problem
```
var dd = new Date('2014-07-01 12:09:35'); // does not work
var dd = new Date('2014-07-01T12:09:35'); // works
```
To create the date format string as above (using PHP):
```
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