qlik-isolated.js wiki
***

### Include the qlik-isolated.js file
```HTML
<script src="qlik-isolated.min.js"></script>
```
##### with defaults
```HTML
<script>
    var qlikIsolatedLoadConfig = {
        url : 'http://<qlikserver>:<port>',
        prefix : '/'
    }
</script>
<script src="qlik-isolated.min.js"></script>
```
Now you no longer need to specify the base url in any of qlikIsolated functions
***
### Get Qlik object
##### on demand
```javascript
qlikIsolated
    .getQlik('http://<qlikserver>:<port>')
    .then(function(qlik){
        // qlik object can be access here
    })
```
or if the `qlikIsolatedLoadConfig` object is specified,
```javascript
qlikIsolated
    .getQlik()
    .then(function(qlik){
        // qlik object can be access here
    })
```
##### auto load and make global
Specifying `makeGlobal: true` in `qlikIsolatedLoadConfig` object will load qlik.js and make it globally available in the window object
```HTML
<script>
    var qlikIsolatedLoadConfig = {
        url : 'http://<qlikserver>:<port>',
        prefix : '/',
		makeGlobal: true
    }
</script>
<script src="qlik-isolated.min.js"></script>
```
##### auto load with callback
Specifying a callback in `qlikIsolatedLoadConfig` will load qlik.js and pass the qlik object as parameter to the callback function
```HTML
<script>
    var qlikIsolatedLoadConfig = {
        url : 'http://<qlikserver>:<port>',
        prefix : '/',
		successCallback: function(q) { // q = qlik object  },
        failureCallback: function(e) { // e = error }
    }
</script>
<script src="qlik-isolated.min.js"></script>
```
##### auto load with callback and make global
specifying both `makeGlobal: true` and a callback will load qlik.js, make it globally available and invoke the callback. 

***
### Embed Qlik objects
To embed qlik objects such as charts, sheets etc., the app id, object id (in case of object) or sheet id (in case of embedding the entire sheet) and base url (if not already specified through qlikIsolatedLoadConfig) are required.

```HTML
<div id='myDiv'></div>
```
To load a qlik object (say, with id 'AbcDeF' from app of id 'My App.qvf') into the above div:
##### embedding objects

```javascript
var appId = 'My App.qvf';
var objId = 'AbcDeF';
var baseUrl = 'https://myQlikServer:4848';
qlikIsolated.getObjectIsolated($('#myDiv'), appId, objId, '', baseUrl); 
```
##### embedding sheets

```javascript
var appId = 'My App.qvf';
var sheetId = 'gHiJKl';
// assume baseUrl is already specified in config
qlikIsolated.getObjectIsolated($('#myDiv'), appId, '', sheetId); 
```
##### other options
```javascript
var appId = 'My App.qvf';
var objId = 'AbcDeF';
// assume baseUrl is already specified in config
var showSelectionBar = true;
var clearSelection = true;
var disableInteraction = true;
var disableSelection = true;
var disableAnimation = true;
var selections = ['FieldName1,Value1', 'FieldName2, value1, value2'];
qlikIsolated
	.getObjectIsolated($('#myDiv'), appId, objId, '', '',
				showSelectionBar, clearSelection, disableInteraction,
				disableSelection, disableAnimation, selections); 
```
***
### Embed Selection Bar
When you have a number of qlik objects on the page, and you would like to have a common selection bar (say, at the top), you can load just the selection bar into a div as follows:
```javascript
var appId = 'My App.qvf';
var baseUrl = 'https://myQlikServer:4848';
qlikIsolated.getSelectionBarIsolated($('#myDiv'), appId, baseUrl); 
```
##### other options
`clearSelection, disableInteraction, disableSelection, disableAnimation, selections` 
