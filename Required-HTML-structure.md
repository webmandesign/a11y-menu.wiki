For script to work well, you need to make sure your navigation menu follows this HTML structure:

```
<Container>
  ...
  <MenuItem>
    <a href="...">A page</a>
    <SubMenuContainer>
      <MenuItem>
        <a href="...">Another page</a>
        ...
      </MenuItem>
      ...
    </SubMenuContainer>
  </MenuItem>
  ...
</Container>
```