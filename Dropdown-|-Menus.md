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