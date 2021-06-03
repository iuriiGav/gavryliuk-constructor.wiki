<details>

  <summary>dropdown-menu-slide-from-trigger</summary><br>

**HTML Code:**

```
  <button aria-expanded="false" aria-controls="dropdown-menu-slide-from-trigger-content" id="dropdown-menu-slide-from-trigger" class='btn-dropdown-menu-slide-from-trigger js--dropdown-menu-slide-from-trigger-trigger js--btn-dropdown-trigger-swap-to-x'>
    <div class="btn-dropdown-swap-to-x__container ig-p-0">
      <span class="btn-dropdown-swap-to-x__arrow"></span>
    </div>
  </button>
  <div id="dropdown-menu-slide-from-trigger-content" role="region" aria-labelledby="dropdown-menu-slide-from-trigger" class='dropdown-menu-slide-from-trigger__content-container'>
    <ul>
      <li class='dropdown-menu-slide-from-trigger__menu-item'><a href="#">Profile</a></li>
      <li class='dropdown-menu-slide-from-trigger__menu-item'><a href="#">Profile settings</a></li>
      <li class='dropdown-menu-slide-from-trigger__menu-item'><a href="#">Help</a></li>
      <li class='dropdown-menu-slide-from-trigger__menu-item'><a href="#">Sign out</a></li>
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

  <summary>dropdown-menu-simple-appear</summary><br>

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

`import {  dropdownMenuSimpleAppearTrigger } from "../../../node_modules/wp-ig-components/wp-ig-components/js/global/dropdowns/menus/dropdowns-menu-simple-appear";`

By default, if there are more than one dropdown with the same trigger, they will open on click and wouldn't collapse each other. If you want one menu to collapse when you click on the other, call the action passing argument `true`, e.g. `dropdownMenuSimpleAppearTrigger(true);`

**Import SCSS file:**

`@import "../../../node_modules/wp-ig-components/wp-ig-components/scss/components/dropdowns/menus/dropdowns-menu-simple-appear";`

Adjust SCSS:

```

.btn-dropdown-menu-simple-appear {
  --dropdown-menu-simple-appear-bg-color-rgb: 0, 0, 0;
  --dropdown-menu-simple-appear-bg-color-opacity: 0.2;
  --dropdown-menu-simple-appear-padding: 1rem;

}
.dropdown-menu-simple-appear__container {
  --dropdown-menu-simple-appear-min-width: 280px;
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




<details>

  <summary>dropdown-menu-animated - COLLECTION</summary><br>

Import SCSS file:

`@import "../../../node_modules/wp-ig-components/wp-ig-components/scss/components/dropdowns/menus/dropdowns-menu-animated";`

_This SCSS file serves all the menus in this collection_

**Import JS file** ONLY IF YOU OPEN DROPDOWN MENU ON HOVER:

`import { dmaCloseOtherMenusOnKeyupOutside } from "../../../node_modules/wp-ig-components/wp-ig-components/js/global/dropdowns/menus/dropdowns-menu-animated";`

Call the function passing accessible trigger as an argument: `dmaCloseOtherMenusOnKeyupOutside("js--dma-dropdown-accessible-hover-trigger");` 


**Import JS file** ONLY IF YOU NEED: 

1. Animate each menu item separately

`import { dmaAnimateEachItem } from "../../../node_modules/wp-ig-components/wp-ig-components/js/global/dropdowns/menus/dropdowns-menu-animated";`

2. You don't want hidden menu to appear on hover, but you want it to appear on click.

`import { dmaJsHoverOffOpenDropdown } from "../../../node_modules/wp-ig-components/wp-ig-components/js/global/dropdowns/menus/dropdowns-menu-animated";`

**Import JS file** ONLY IF YOU KEEP DROPDOWN SHOW ON HOVER:

1. Open dropdown on SPACE or ENTER click
`import { activateElementOnSpaceOrEnterKeyClick } from "../../../node_modules/wp-ig-components/wp-ig-components/js/global/global-funtions/activate-element-on-space-or-enter-key-click";`

Call the function with 3 arguments: element's trigger, activation class, activation class target (by default it is set to `'parent'`. In this case activation class is set to the parent element of the button. If you specify `'this'` as an argument, the activation class will be set to the element's trigger). E.g. `activateElementOnSpaceOrEnterKeyClick("js--dma-dropdown-accessible-hover-trigger", "dma-item-active", "this");`



<details>

  <summary>Animate whole menu</summary><br>

### dma-animation__scale-down

**HTML Code:**

```
<nav>
    <ul class="dma__container">
        <li class="dma__label">
            Scale Down
            <ul class="dma__hiddent-content dma__hiddent-content--animated dma-animation__scale-down">
                <li>Item 1</li>
                <li>Item 2</li>
                <li>Item 3</li>
                <li>Item 4</li>
                <li>Item 5</li>
            </ul>
        </li>
    </ul>
</nav>
```

### dma-animation__rotate-x

**HTML Code:**

```
<nav>
    <ul class="dma__container">
        <li class="dma__label">
            RotateX
            <ul class="dma__hiddent-content dma__hiddent-content--animated dma-animation__rotate-x">
                <li>Item 1</li>
                <li>Item 2</li>
                <li>Item 3</li>
                <li>Item 4</li>
                <li>Item 5</li>
            </ul>
        </li>
    </ul>
</nav>
```
### dma-animation__translate-z

**HTML Code:**

```
<nav>
    <ul class="dma__container">
        <li class="dma__label">
            TranslateZ
            <ul class="dma__hiddent-content dma__hiddent-content--animated dma-animation__translate-z">
                <li>Item 1</li>
                <li>Item 2</li>
                <li>Item 3</li>
                <li>Item 4</li>
                <li>Item 5</li>
            </ul>
        </li>
    </ul>
</nav>
```

### dma-animation__scale-up

**HTML Code:**

```
<nav>
    <ul class="dma__container">
        <li class="dma__label">
            Scale
            <ul class="dma__hiddent-content dma__hiddent-content--animated dma-animation__scale-up">
                <li>Item 1</li>
                <li>Item 2</li>
                <li>Item 3</li>
                <li>Item 4</li>
                <li>Item 5</li>
            </ul>
        </li>
    </ul>
</nav>
```

### dma-animation__rotate-y

**HTML Code:**

```
<nav>
    <ul class="dma__container">
        <li class="dma__label">
            Rotate Y
            <ul class="dma__hiddent-content dma__hiddent-content--animated dma-animation__rotate-y">
                <li>Item 1</li>
                <li>Item 2</li>
                <li>Item 3</li>
                <li>Item 4</li>
                <li>Item 5</li>
            </ul>
        </li>
    </ul>
</nav>
```


</details>


<details>

  <summary>Animate each list item separately</summary><br>

_To animate each `li` in dropdown separately, import js file and call the function `dmaAnimateEachItem`_

Separate animation is triggered by JS function, as a backup, the class `dma__hiddent-content--animated` will open dropdown without animation for users who turned of JS support.

### js--dma-animation-translate-y


**HTML Code:**

```
<nav>
    <ul class="dma__container">
        <li class="dma__label">
            TranslateY
            <ul class="dma__hiddent-content dma__hiddent-content--animated js--dma-animate-each-item js--dma-animation-translate-y">
                <li class="dma__hiddent-content-item">Item 1</li>
                <li class="dma__hiddent-content-item">Item 2</li>
                <li class="dma__hiddent-content-item">Item 3</li>
                <li class="dma__hiddent-content-item">Item 4</li>
                <li class="dma__hiddent-content-item">Item 5</li>

            </ul>
        </li>
    </ul>
</nav>
```

### js--dma-animation-rotate-x

**HTML Code:**

```
<nav>
    <ul class="dma__container">
            <li class="dma__label">
            RotateX
            <ul class="dma__hiddent-content dma__hiddent-content--animated js--dma-animate-each-item  js--dma-animation-rotate-x">
                <li class="dma__hiddent-content-item">Item 1</li>
                <li class="dma__hiddent-content-item">Item 2</li>
                <li class="dma__hiddent-content-item">Item 3</li>
                <li class="dma__hiddent-content-item">Item 4</li>
                <li class="dma__hiddent-content-item">Item 5</li>
            </ul>
        </li>
    </ul>
</nav>
```

### js--dma-animation-translate-z

**HTML Code:**

```
<nav>
    <ul class="dma__container">
        <li class="dma__label">
            TranslateZ
            <ul class="dma__hiddent-content dma__hiddent-content--animated js--dma-animate-each-item js--dma-animation-translate-z">
                <li class="dma__hiddent-content-item">Item 1</li>
                <li class="dma__hiddent-content-item">Item 2</li>
                <li class="dma__hiddent-content-item">Item 3</li>
                <li class="dma__hiddent-content-item">Item 4</li>
                <li class="dma__hiddent-content-item">Item 5</li>
            </ul>
        </li>
    </ul>
</nav>
```

### js--dma-animation-scale-z

**HTML Code:**

```
<nav>
    <ul class="dma__container">
        <li class="dma__label">
            Scale
            <ul class="dma__hiddent-content dma__hiddent-content--animated js--dma-animate-each-item js--dma-animation-scale-z">
                <li class="dma__hiddent-content-item">Item 1</li>
                <li class="dma__hiddent-content-item">Item 2</li>
                <li class="dma__hiddent-content-item">Item 3</li>
                <li class="dma__hiddent-content-item">Item 4</li>
                <li class="dma__hiddent-content-item">Item 5</li>
            </ul>
        </li>
    </ul>
</nav>
```

### js--dma-animation-translate-x

**HTML Code:**

```
<nav>
    <ul class="dma__container">
        <li class="dma__label">
            TranslateX
            <ul class="dma__hiddent-content dma__hiddent-content--animated js--dma-animate-each-item  js--dma-animation-translate-x">
                <li class="dma__hiddent-content-item">Item 1</li>
                <li class="dma__hiddent-content-item">Item 2</li>
                <li class="dma__hiddent-content-item">Item 3</li>
                <li class="dma__hiddent-content-item">Item 4</li>
                <li class="dma__hiddent-content-item">Item 5</li>
            </ul>
        </li>
    </ul>
</nav>
```

</details>

<details>

  <summary>Open Dropdown on Click only</summary><br>

By default, the hidden menu appears when you are hovering over the label. To prevent this behavior and reveal the hidden content on click only:

1. Import and call the function `dmaJsHoverOffOpenDropdown`.

2. Add classes `dma--hover-off js--dma-hover-off` to `dma__container`. 

3. Add class `js--dma-dropdown-trigger` to `dma__label`.

HTML Code Example:

```
<nav>
    <ul class="dma__container dma--hover-off js--dma-hover-off">
        <li class="dma__label js--dma-dropdown-trigger">
            Scale Down
            <ul class="dma__hiddent-content dma__hiddent-content--animated dma-animation__scale-down">
                <li>Item 1</li>
                <li>Item 2</li>
                <li>Item 3</li>
                <li>Item 4</li>
                <li>Item 5</li>
            </ul>
        </li>
    </ul>
</nav>
```


</details>

</details>
