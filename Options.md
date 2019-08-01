The script is fully configurable by supplying a global `a11yMenuConfig` options object in your JavaScript code. If no global `a11yMenuConfig` is defined, the script uses its default option values.

## Default option values

```
var a11yMenuConfig = {
	// {String} Required navigational menu container(s) selector.
	'menu_selector': 'nav .menu',
	// {String} Required child menu selector.
	'child_menu_selector': '.sub-menu',
	// {String} Required sub menu toggle class.
	'expanded_class': 'has-expanded-sub-menu',
	// {Object} Object of attribute name and value pairs for created toggle button.
	'button_attributes': {
		// {String} Default button class.
		'class': 'button-toggle-sub-menu',
		// {Object/String} If object, attribute value dynamically changes. If string, value is static.
		'aria-label': {
			'collapse': 'Collapse child menu',
			'expand': 'Expand child menu'
		},
	},
	// {Object} Array of enabled functionality modes.
	'mode': [ 'tab', 'esc', 'button', 'touch' ]
};
```

### `menu_selector` (required)
 
Configures a selector by which the script searches for your [menu container(s)](/webmandesign/a11y-menu/wiki/Required-HTML-structure#container).  
Default is `nav .menu`.

### `child_menu_selector` (required)
 
Configures a selector by which the script searches for your [sub menu containers](/webmandesign/a11y-menu/wiki/Required-HTML-structure#submenucontainer) in each menu container.  
Default is `.sub-menu`.

### `expanded_class` (required)
 
Configures a class the script applies on a focused menu item(s) containing a sub menu.  
Default is `has-expanded-sub-menu`.

### `button_selector` (optional)

Configures a selector by which the script searches for the sub menu toggle button.  
By default the script creates these buttons for you. Modify this option when you are using a custom button (in which case don't forget to configure the `button_attributes` option too).  
Providing an empty value bypasses the whole button functionality provided by the script.  
Default is `button[aria-expanded]`.

### `button_attributes` (optional)

If a toggle button is being created by the script, you can tweak its attributes here. Provide an object of `'attribute': 'value'` pairs. The only exception is `aria-label` attribute, where you can also provide an object as a value:
```
'aria-label': {
  'collapse': 'Collapse child menu',
  'expand': 'Expand child menu',
}
```
This will cause `aria-label` attribute value to toggle depending on the state of the sub menu (if sub menu is collapsed the `expand` value is used, if sub menu is expanded the `collapse` value is used).

Providing an empty value bypasses the button creation by the script.

See above for default value.


## Example: WordPress

In WordPress you can configure the options after [enqueuing the `a11y-menu.dist.min.js` file](https://developer.wordpress.org/reference/functions/wp_enqueue_script/) with [`wp_localize_script()`](https://developer.wordpress.org/reference/functions/wp_localize_script/):
```
<?php

function my_enqueue_a11y_menu() {
  $options = array(
    'menu_selector'       => 'nav .menu',
    'child_menu_selector' => '.sub-menu',
    'expanded_class'      => 'has-expanded-sub-menu',
    'button_selector'     => 'button[aria-expanded]',
    'button_attributes'   => array(
      'class'      => 'button-toggle-sub-menu',
      'aria-label' => array(
        'collapse' => esc_html__( 'Collapse child menu', 'my-text-domain' ),
        'expand'   => esc_html__( 'Expand child menu', 'my-text-domain' ),
      ),
    ),
  );

  wp_enqueue_script( 'a11y-menu', 'https://my.url/path/to/a11y-menu.dist.min.js', array(), '1.0.0', true );
  wp_localize_script( 'a11y-menu', 'a11yMenuConfig', $options );
}
add_action( 'wp_enqueue_scripts', 'my_enqueue_a11y_menu' );

```