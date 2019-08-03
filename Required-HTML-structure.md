For script to work well, you need to make sure your navigation menu follows this HTML structure:

```html
<Container>
  ⋮
  <MenuItem>
    <a href="…">…</a> <!-- Must be a direct descendant of <MenuItem> -->
    <SubMenuContainer> <!-- Must be a direct descendant of <MenuItem> -->
      <MenuItem>
        <a href="…">…</a>
        ⋮
      </MenuItem>
      ⋮
    </SubMenuContainer>
  </MenuItem>
  ⋮
</Container>
```

## `<Container>`

This is your navigation menu container. The HTML tag is irrelevant.

The selector is configurable in script options where the default value is set to `nav .menu`. The script runs all its logic on each instance of containers found.

## `<MenuItem>`

This is your menu item container. The HTML tag is irrelevant, usually it is a list item tag, the [`<li>`](https://www.w3schools.com/tags/tag_li.asp).

If the menu item contains a sub menu, script applies `aria-haspopup="true"` attribute on the menu item. Also, if the menu item receives focus (within), the script applies class of `has-expanded-sub-menu` on the menu item. The class is configurable in script options.

_Example:_  
[In WordPress](https://developer.wordpress.org/reference/functions/wp_nav_menu/) this usually is `li.menu-item` or `li.menu-item.menu-item-has-children` respectively.

## `<a href="…">…</a>`
**Must be a direct descendant of `<MenuItem>`.**

This is your menu item link. The HTML should be [`<a>`](https://www.w3schools.com/tags/tag_a.asp).

If the menu item contains a sub menu, the script applies its touch event logic on `a[href]` selector. Also, focusing such link applies a `has-expanded-sub-menu` class on the menu item (and its parents).

## `<SubMenuContainer>`

**Must be a direct descendant of `<MenuItem>`.**

This is your sub menu container. The HTML tag is irrelevant, but usually this is an unordered list tag, the [`<ul>`](https://www.w3schools.com/tags/tag_ul.asp).

The selector is configurable in script options where the default value is set to `.sub-menu`.

The script prepend the sub menu with a `<button class="button-toggle-sub-menu" aria-expanded="false" aria-label="Expand child menu"></button>` by default. The button attributes are configurable via script options. Clicking the button toggles `has-expanded-sub-menu` class on the parent menu item and toggles value for button's `aria-expanded` and `aria-label` attributes.

_Example:_  
[In WordPress](https://developer.wordpress.org/reference/functions/wp_nav_menu/) this usually is `ul.sub-menu`.