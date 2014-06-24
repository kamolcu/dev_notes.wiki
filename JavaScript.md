### Ensure the page is ready to be manipulated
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