The script is fully configurable by supplying a global `a11yMenuConfig` options object in your JavaScript code. If no global `a11yMenuConfig` is defined, the script uses its default option values.

## Default option values

```
var a11yMenuConfig = {
  'menu_selector'       : 'nav .menu',
  'child_menu_selector' : '.sub-menu',
  'expanded_class'      : 'has-expanded-sub-menu',
  'button_selector'     : 'button[aria-expanded]',
  'button_attributes'   : {
    'class'      : 'button-toggle-sub-menu',
    'aria-label' : {
      'collapse' : 'Collapse child menu',
      'expand'   : 'Expand child menu',
    },
  },
};
```

### `menu_selector`

Required option.  
Configures a selector by which the script searches for your [menu container(s)](/webmandesign/a11y-menu/wiki/Required-HTML-structure#container).  
Default is `nav .menu`.

### `child_menu_selector`

Required option.  
Configures a selector by which the script searches for your [sub menu containers](/webmandesign/a11y-menu/wiki/Required-HTML-structure#submenucontainer) in each menu container.  
Default is `.sub-menu`.

### `expanded_class`

Required option.  
Configures a class the script applies on a focused menu item containing a sub menu.  
Default is `has-expanded-sub-menu`.

### `button_selector`

Optional.  
Configures a selector by which the script searches for the sub menu toggle button. By default the script creates these buttons for you. Modify this option when you are using a custom button (in that case don't forget to configure or empty the `button_attributes` option too). Providing an empty value bypasses the whole button functionality provided by the script.  
Default is `button[aria-expanded]`.

### `button_attributes`

Optional.  
If a toggle button is being created by the script, you can tweak its attributes here. Provide an object of `'attribute-name': 'value'` pairs. The only exception is `aria-label` attribute value, which can also take an object of:
```
'aria-label': {
  'collapse': 'Collapse child menu',
  'expand': 'Expand child menu',
}
```
This will make sure the `aria-label` value is toggled with the state of the sub menu (if it is collapsed the `expand` value is used, if sub menu is expanded the `collapse` value is used).

Providing an empty value will bypass the button creation by the script.

See above for default value.


## Example: WordPress