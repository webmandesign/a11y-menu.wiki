Let's say you are not hiding (collapsing) sub menus on mobile screens, so you only want to enable TAB key navigation and use it together with standard hover behavior on large screens.

Here is how to achieve that:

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

## 2. Apply CSS styles

Everything else is controlled by some CSS code:

```
/* Toggling sub menu: */

	.sub-menu {
		/**
		 * IMPORTANT:
		 * We can not hide a sub menu with `display: none;`
		 * as it prevents any element within to receive focus,
		 * thus rendering such sub menu completely inaccessible.
		 */
		transform: scaleY(0);
		transform-origin: top left;
	}

	.has-expanded-sub-menu > .sub-menu {
		transform: scaleY(1);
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