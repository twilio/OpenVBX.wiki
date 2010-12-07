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
   addJS('ui.datepicker.js');
```

###Include the theme using jQuery:

Assuming the plugin name, 'MyPlugin', use this in a file included with `addJS()`.

```js
   $('head').append('<link rel="stylesheet" href="'+OpenVBX.assets
      +'plugins/MyPlugin/jquery-ui-1.7.3.custom.css" type="text/css" />');
```