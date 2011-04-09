<i>Note: This method worked for jQuery's datepicker, other UI elements have not been tested.</i>

###Download the needed jQueryUI libraries.
[Use the 1.7.3 version](http://jqueryui.com/download), OpenVBX already has that core.
###Extract the specific file(s) needed to your plugin directory.
To use the daatepicker, extract `/development-bundle/ui/ui.datepicker.js` to your plugin directory.
###Extract the theme(s) needed to your plugin directory.
To use ui-lightness, extract the contents of `/development-bundle/themes/ui-lightness/` to your plugin directory.
###Include the jQuery files.
In the plugin page script:

```php
   <?php
   OpenVBX::addJS('ui.datepicker.js');
```

###Include the theme using jQuery:

There may be a better way that this, but to add the necessary stylesheet, first determine the asset path for the plugin by checking the included jQueryUI script, then append the stylesheet.

```js
   //find the correct asset path for the plugin
   var assetPath = $('script[src*="ui.datepicker.js"]').attr('src').replace('/ui.datepicker.js', '');
   //add date picker css
   $('head').append('<link rel="stylesheet" href="'+assetPath+'/jquery-ui-1.7.3.custom.css" type="text/css" />');

```