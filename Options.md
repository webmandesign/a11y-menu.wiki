The script is fully configurable by supplying a global `a11yMenuConfig` options object in your JavaScript code. If no global `a11yMenuConfig` is defined, the script uses its default option values.

## Default option values

```javascript
var a11yMenuConfig = {
	'menu_selector'       : 'nav .menu',
	'child_menu_selector' : '.sub-menu',
	'expanded_class'      : 'has-expanded-sub-menu',
	'button_attributes'   : {
		'class'      : 'button-toggle-sub-menu',
		'aria-label' : {
			'collapse' : 'Collapse child menu',
			'expand'   : 'Expand child menu'
		}
	},
	'mode': [ 'tab', 'esc', 'button', 'touch' ]
};
```

### `menu_selector` (required)
 
Configures a selector used to search for your [menu container(s)](/webmandesign/a11y-menu/wiki/Required-HTML-structure#container).  
Default is `nav .menu`.

### `child_menu_selector` (required)
 
Configures a selector used to search for your [sub menu containers](/webmandesign/a11y-menu/wiki/Required-HTML-structure#submenucontainer) in each menu container.  
Default is `.sub-menu`.

### `expanded_class` (required)
 
Configures a class applied on menu item(s) with expanded sub menu.  
Default is `has-expanded-sub-menu`.

### `button_attributes` (optional)

If a toggle button is being created by the script, you can tweak its attributes here. Provide an object of `'attribute': 'value'` pairs. The only exception is `aria-label` attribute, where you can also provide an object as a value:
```
// Providing object dynamically changes the value of `aria-label` attribute:
'aria-label' : {
  'collapse' : 'Collapse child menu',
  'expand'   : 'Expand child menu'
}

// Providing string sets a static value for `aria-label` attribute:
'aria-label' : 'Toggle child menu'
```
This will cause `aria-label` attribute value to toggle depending on the state of the sub menu (if sub menu is collapsed the `expand` value is used, if sub menu is expanded the `collapse` value is used).

See above for default value.

### `mode` (optional)
 
An array of enabled functionality modes in the script. By default all functionality modes are enabled.  
Default is `[ 'tab', 'esc', 'button', 'touch' ]`. (`touch` mode requires the `tab` mode to be enabled.)


## Example: WordPress

In WordPress you can configure the options after [enqueuing the `a11y-menu.dist.min.js` file](https://developer.wordpress.org/reference/functions/wp_enqueue_script/) with [`wp_localize_script()`](https://developer.wordpress.org/reference/functions/wp_localize_script/):
```php
<?php

function my_enqueue_a11y_menu() {
	$options = array(
		'menu_selector'       => 'nav .menu',
		'child_menu_selector' => '.sub-menu',
		'expanded_class'      => 'has-expanded-sub-menu',
		'button_attributes'   => array(
			'class'      => 'button-toggle-sub-menu',
			'aria-label' => array(
				'collapse' => esc_html__( 'Collapse child menu', 'my-text-domain' ),
				'expand'   => esc_html__( 'Expand child menu', 'my-text-domain' ),
			),
		),
		'mode' => array( 'tab', 'esc', 'button', 'touch' ),
	);

	wp_enqueue_script( 'a11y-menu', 'https://my.url/path/to/a11y-menu.dist.min.js', array(), '1.0.0', true );
	wp_localize_script( 'a11y-menu', 'a11yMenuConfig', $options );
}
add_action( 'wp_enqueue_scripts', 'my_enqueue_a11y_menu' );

```