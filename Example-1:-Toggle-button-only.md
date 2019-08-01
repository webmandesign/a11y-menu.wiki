This is actually pretty easy use case when we only have a sub menu toggle button. Sub menus are being expanded and collapsed only on toggle button click/touch/press.

Here is how to achieve that:

## 1. Configuring the script

We can turn off the functionality we don't need by providing the [`mode` option](/webmandesign/a11y-menu/wiki/Options):

```javascript
var a11yMenuConfig = {
	'mode' : [ 'button', 'touch', 'esc' ],
};
```

## 2. Apply CSS styles

Everything else is controlled by some CSS code. We can hide sub menus with `display: none;` as we do not need to check the focus within.

Here is the CSS code needed:

```css
/* Toggling sub menu: */

	.sub-menu {
		display: none;
	}

	.has-expanded-sub-menu > .sub-menu {
		display: block;
	}

/* Changing toggle button state visibly: */

	.button-toggle-sub-menu::before {
		content: '+';
	}

	.has-expanded-sub-menu > .button-toggle-sub-menu::before {
		content: '-';
	}
```

And we are done :) Surely, this is only an example of essential code. Feel free to style your menus your way and adapt the code provided to your needs.