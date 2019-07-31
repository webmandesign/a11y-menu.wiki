@todo

How to:

## 1. Configuring the script

We can turn off the functionality we don't need by providing an empty values for [script options](/webmandesign/a11y-menu/wiki/Options):
```
var a11yMenuConfig = {
  'menu_selector'       : 'nav .menu',
  'child_menu_selector' : '.sub-menu',
  'expanded_class'      : 'has-expanded-sub-menu',
  'button_selector'     : '',
};
```