This is actually pretty easy use case when we only have a sub menu toggle button. Sub menus are being expanded and collapsed only on toggle button click/touch/press.

How to:  
No need to tweak the [script options](/webmandesign/a11y-menu/wiki/Options) really, unless you need to customize selectors and/or class. Otherwise, everything is done in CSS code.

## CSS styles

Yep, this is all we need. We just leave the script do its job and we can control everything with some CSS styles. We can also hide sub menus with `display: none;` as we do not need to check the focus within.

Here is the CSS code needed:

```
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