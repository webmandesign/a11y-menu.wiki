Let's say you are not hiding (collapsing) sub menus on mobile screens, so you only want to enable TAB key navigation and use it together with standard hover behavior on large screens.

Here is how to achieve that:

## 1. Configuring the script

We can turn off the functionality we don't need by providing an empty values for [script options](/webmandesign/a11y-menu/wiki/Options):

```javascript
var a11yMenuConfig = {
	'mode' : [ 'tab', 'esc', 'touch' ],
};
```

## 2. Apply CSS styles

Everything else is controlled by some CSS code:

```css
@media (min-width: 1025px) {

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

	/* Expanding the sub menu on mouse hover and TAB key: */
	[aria-haspopup]:hover > .sub-menu,
	.has-expanded-sub-menu > .sub-menu {
		transform: scaleY(1);
	}

	/* Indicate sub menu toggle state: */

		[aria-haspopup] {
			position: relative;
			padding-right: 20px;
		}

		[aria-haspopup]::before {
			content: '+';
			position: absolute;
			right: 0;
			width: 20px;
			text-align: center;
		}

		/* Changing the state on menu item mouse hover and TAB key: */
		[aria-haspopup]:hover::before,
		.has-expanded-sub-menu::before {
			content: '-';
		}

}
```

And we are done :) Surely, this is only an example of essential code. Feel free to style your menus your way and adapt the code provided to your needs.