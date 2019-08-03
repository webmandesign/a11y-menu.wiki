This is a very common use case when we want to use a toggle button on mobile devices and hover and TAB key navigation on large screens.

How to:  
No need to tweak the [script options](/webmandesign/a11y-menu/wiki/Options) really, unless you need to customize selectors and/or class. Otherwise, everything is done in CSS code.

## CSS styles

Leaving the script do its job we can control everything with some CSS code. Here we are using a mobile-first approach to our styles:

```css
/* Indicate the toggle button state: */

	.button-toggle-sub-menu::before {
		content: '+';
	}

	/* Change the state on menu item mouse hover and TAB key: */
	[aria-haspopup]:hover > .button-toggle-sub-menu::before,
	.has-expanded-sub-menu > .button-toggle-sub-menu::before {
		content: '-';
	}

/* Toggling sub menu on small screen: */

	.sub-menu {
		display: none;
	}

	.has-expanded-sub-menu > .sub-menu {
		display: block;
	}

/* Toggling sub menu on large screen: */

	@media (min-width: 1025px) {

		.sub-menu {
			/**
			 * IMPORTANT:
			 * We can not hide a sub menu with `display: none;`
			 * as it prevents any element within to receive focus,
			 * thus rendering such sub menu completely inaccessible.
			 * In this example we simply shrink the sub menu down.
			 */
			display: block;
			transform: scaleY(0);
			transform-origin: top left;
		}

		/* Expanding the sub menu on mouse hover and TAB key: */
		[aria-haspopup]:hover > .sub-menu,
		.has-expanded-sub-menu > .sub-menu {
			transform: scaleY(1);
		}

		/**
		 * Optionally, you can make the toggle button
		 * non-clickable on large screens.
		 * Or if you want, just hide it completely…
		 */
		.button-toggle-sub-menu {
			pointer-events: none;
		}

	}
```

And we are done :) Surely, this is only an example of essential code. Feel free to style your menus your way and adapt the code provided to your needs.