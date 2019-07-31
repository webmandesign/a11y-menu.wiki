For script to work well, you need to make sure your navigation menu follows this HTML structure:

```
<Container>
  ...
  <MenuItem>
    <a href="...">...</a>
    <SubMenuContainer>
      <MenuItem>
        <a href="...">...</a>
        ...
      </MenuItem>
      ...
    </SubMenuContainer>
  </MenuItem>
  ...
</Container>
```

## `<Container>`

This is your navigational menu container. The HTML tag is irrelevant.

The selector is configurable in script options, by default it looks for `nav .menu`.

## `<MenuItem>`

This is your navigational menu item container. The HTML tag is irrelevant, but usually this is a list item tag, the `<li>`. For example, [in WordPress](https://developer.wordpress.org/reference/functions/wp_nav_menu/) this should usually be `li.menu-item` or `li.menu-item.menu-item-has-children` respectively.

If the menu item contains a sub menu, script applies `aria-haspopup="true"` attribute on the menu item. Also, if the menu item receives focus (within), the script applies class of `has-expanded-sub-menu` on the menu item. The class is configurable in script options.

## `<a href="...">...</a>`

## `<SubMenuContainer>`

This is your sub menu item container. The HTML tag is irrelevant, but usually this is an unordered list tag, the `<ul>`. For example, [in WordPress](https://developer.wordpress.org/reference/functions/wp_nav_menu/) this should usually be `ul.sub-menu`.

The selector is configurable in script options, by default it looks for `.sub-menu`.