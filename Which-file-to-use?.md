In your projects, load the `a11y-menu.dist.min.js` file. It is a distribution ready compiled and minified version of the development `a11y-menu.js` file.

## Example: Loading in WordPress

In WordPress load the file using [wp_enqueue_script()](https://developer.wordpress.org/reference/functions/wp_enqueue_script/) function:
```php
<?php

function my_enqueue_a11y_menu() {
	wp_enqueue_script( 'a11y-menu', 'https://my.url/path/to/a11y-menu.dist.min.js', array(), '1.0.1', true );
}
add_action( 'wp_enqueue_scripts', 'my_enqueue_a11y_menu' );

```
For a more thorough example with script options please refer to [options wiki page](/webmandesign/a11y-menu/wiki/Options#example-tweaking-options-in-wordpress).