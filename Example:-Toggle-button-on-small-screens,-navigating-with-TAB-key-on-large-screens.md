This is a very common use case when we want to use a toggle button on mobile devices and hover and TAB key navigation on large screens.

How to:  
No need to tweak the [script options](/webmandesign/a11y-menu/wiki/Options) really, unless you need to customize selectors and/or class. Otherwise, everything is done in CSS code.

## CSS styles

Leaving the script do its job we can control everything with some CSS code. Here we are using a mobile-first approach to our styles:

```
/* Changing toggle button state visibly: */

	.button-toggle-sub-menu::before {
		content: '+';
	}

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
			 */
			display: block;
			transform: scaleY(0);
			transform-origin: top left;
		}

		.has-expanded-sub-menu > .sub-menu {
			transform: scaleY(1);
		}

	}
```

And we are done :) Surely, this is only an example of essential code. Feel free to style your menus your way and adapt the code provided to your needs.