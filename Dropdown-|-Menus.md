<details>

  <summary>dropdown-menu-slide-from-trigger-trigger</summary><br>

**HTML Code:**

```
  <div class='js--dropdown-menu-slide-from-trigger-trigger'>
    <div class="btn-dropdown-swap-to-x__container ig-p-0 js--btn-dropdown-trigger-swap-to-x">
      <span class="btn-dropdown-swap-to-x__arrow"></span>
    </div>
  </div>
  <div class='dropdown-menu-slide-from-trigger__content-container'>
    <ul>
      <li class='dropdown-menu-slide-from-trigger__menu-item'>Profile</li>
      <li class='dropdown-menu-slide-from-trigger__menu-item'>Profile settings</li>
      <li class='dropdown-menu-slide-from-trigger__menu-item'>Help</li>
      <li class='dropdown-menu-slide-from-trigger__menu-item'>Sign out</li>
    </ul>
  </div>
```

You can use any button or icon to indicate a dropdown menu but it must be wrapped in a div with a class `js--dropdown-menu-slide-from-trigger-trigger`

**Import SCSS:** 

`@import "../../../node_modules/wp-ig-components/wp-ig-components/scss/components/dropdowns/menus/dropdowns-menu-slide-from-trigger-element";`

**Adjust:**

```
.dropdown-menu-slide-from-trigger__content-container { 
--dropdown-menu-slide-from-trigger-min-width: 140px;
--dropdown-menu-slide-from-trigger-padding: 8px 0;
--dropdown-menu-slide-from-trigger-bg-color: #fff;
--dropdown-menu-slide-from-trigger-border: 1px solid rgba(0, 0, 0, 0.1);
--dropdown-menu-slide-from-trigger-menu-item-padding: 5px 16px;
--dropdown-menu-slide-from-trigger-menu-item-text-color: #555;
}
```

**Import JS:**

`import { dropdownMenuSlideFromTrigger } from "../../../node_modules/wp-ig-components/wp-ig-components/js/global/dropdowns/menus/dropdowns-menu-slide-from-trigger-element";`

By default the menu will push the rest of the content down when active, to change that behavior just add `position: absolute` to the class `dropdown-menu-slide-from-trigger__content-container`. Adjust the position with `left:...; right:...;`

</details>


<details>

  <summary>dropdown-menu-simple-appear__container</summary><br>

**HTML Code**

```
<div class="dropdown-menu-simple-appear__container js--btn-dropdown-trigger-active-reverse" tabindex="0" >
    <span class="dropdown-menu-simple-appear__label">Menu</span>

// the dropdown indicator can be chosen optionally from any number of available options
// or custom dropdown icon

    <div class="btn-dropdown-active-reverse__container" >
        <span class="btn-dropdown-active-reverse__arrow"></span>
    </div>
        <ul class="dropdown-menu-simple-appear__options-container">
            <li class="dropdown-menu-simple-appear__list-item">
                Menu Item
            </li>
            <li class="dropdown-menu-simple-appear__list-item">
                Menu Item
            </li>
        </ul>
</div>
```

To activate the button, instead of adding class `js--btn-dropdown-trigger-active-reverse` to the button add it to `dropdown-menu-simple-appear__container`. 

**Import JS:**

`import { btnDropdownsRegisterActivization } from "../../../node_modules/wp-ig-components/wp-ig-components/js/global/buttons/btn-dropdown/shared-functions/btn-dropdowns-register-activization";`

There isn't a dedicated function for the menu, just call the `btnDropdownsRegisterActivization` function with arguments: `btnDropdownsRegisterActivization('js--btn-dropdown-trigger-active-reverse', 'dropdown-menu-simple-appear--active', false);`

**Import SCSS file:**

`@import "../../../node_modules/wp-ig-components/wp-ig-components/scss/components/dropdowns/menus/dropdowns-menu-simple-appear";`

Adjust SCSS:

```
.dropdown-menu-simple-appear__container {
  --dropdown-menu-simple-appear-bg-color-rgb: 0, 0, 0;
  --dropdown-menu-simple-appear-bg-color-opacity: 0.2;
  --dropdown-menu-simple-appear-min-width: 280px;
  --dropdown-menu-simple-appear-padding: 1rem;
  --dropdown-menu-simple-appear-label-color: black;
  --dropdown-menu-simple-appear-label-hover-color-rgb: 255, 255, 255;
  --dropdown-menu-simple-appear-label-hover-color-opacity: 0.8;
  --dropdown-menu-simple-appear-list-item-padding: 2rem;
  --dropdown-menu-simple-appear-list-item-bg-color-rgb: 255, 255, 255;
  --dropdown-menu-simple-appear-list-item-bg-color-opacity: 0.2;
  --dropdown-menu-simple-appear-hover-list-item-bg-color-rgb: 255, 255, 255;
  --dropdown-menu-simple-appear-hover-list-item-bg-color-opacity: 0.5;
}
```


</details>
