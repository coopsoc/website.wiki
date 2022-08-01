Because we're using a custom template, navigation bars are fairly difficult to work with, and might not play nicely with the rest of the website. However, with this guide navigation should be a walk in the park!

## Dropdowns

The original, React version of the website did not include dropdowns, which makes implementing them a problem now. For example, our "About" section requires a dropdown, with a subpage containing "Our Team", but there's no precedent in the repository that we can look to for guidance (since dropdowns don't exist).

The first place to look would be in the [Reactstrap documentation](https://6-4-0--reactstrap.netlify.app/components/navbar/).

> Note: we use an *old* version of Reactstrap (which is why the docs look a little barebones), because we use an *old* version of Bootstrap, Bootstrap 4. Migrating from Bootstrap 4 to 5 requires a *lot* of effort since we would need to change a *lot* of things in the `styles` folder - I'm basically leaving this for future me or the next IT director to sort out :))

In the first section of the docs for the `Navbar` component, we can see the use of `UncontrolledDropdown` to replicate that functionality:

```js
<UncontrolledDropdown nav inNavbar>
  <DropdownToggle nav caret>
    Options
  </DropdownToggle>
  <DropdownMenu right>
    <DropdownItem>
      Option 1
    </DropdownItem>
    <DropdownItem>
      Option 2
    </DropdownItem>
    <DropdownItem divider />
    <DropdownItem>
      Reset
    </DropdownItem>
  </DropdownMenu>
</UncontrolledDropdown>
```

If we ever decide to implement a more complex dropdown option, we can use a regular `Dropdown` instead of an `UncontrolledDropdown` (see docs [here](https://6-4-0--reactstrap.netlify.app/components/dropdowns/)).

The most important things to keep in mind are the `nav` and `inNavbar` properties for our dropdown, which need to be there in order for Reactstrap to recognise that the dropdown is meant for the navigation bar.

After experimenting a little with how navbars work, I realised that just implementing it this way results in the dropdown menu looking a little bit scuffed. If you wish to change up any of the styles, refer to the styling conventions laid out in the Styling page.