# Common Buttons

***

<details>

  <summary>Base class and simple buttons</summary>

Common buttons rely on the base class `btnc`.
[btnc.scss](https://github.com/iuriiGav/gavryliuk-constructor/blob/master/wp-ig-components/scss/components/buttons/btnc/btnc.scss)

Import `btnc` class: 

`@import './path/to/file/../node_modules/wp-ig-components/scss/components/buttons/btnc/btnc';` 

Class `btnc` must always start the string of classes on which this type of buttons depend. 

`<button class="btnc">Button</button>`

The rest of the classes should be written afterwards. Example:

`<button class="btnc btnc--lg btnc--square">Large square button</button>`

### Sizes 
1. `btnc--sm` - Small
2. `btnc` - Default (medium)
3. `btnc--lg` - Large
4. `btnc--xl` - Extra large

### Shapes

1. `btnc` - Rounded
2. `btnc--squre` - Square
3. `btnc--pill` - Pill
4. `btnc--circle` - Circle (_circle button takes only an icon, not a text since it has a set width and height_)

**Modify basic button text and background colors:**

```
.btnc--1 {
    color: your-color;
    background-color: your-color-2;
    border: none;
}
```



</details>

<details>

  <summary>Button Outline</summary>



**Import SCSS file:**

[btnc__outline.scss](https://github.com/iuriiGav/gavryliuk-constructor/blob/master/wp-ig-components/scss/components/buttons/btnc/options/btnc__outline/btnc__outline.scss)

`@import './path/to/file/../node_modules/wp-ig-components/scss/components/buttons/btnc/options/btnc__outline/btnc__outline';`

**HTML Code:**

```
<button class="btnc btnc__outline">
    Send mail
</button>
```


**Options:**

Inverse colors on hover: `btnc__outline--h-invert`

**Modify Button outline text and background colors:**

```
.btnc__outline {
    border: solid 2px var(--your-color);
    color: var(--your-color);
    &--h-invert {
        &:hover {
            background-color: var(--your-color);
            color: var(--your-color-2);
        }
    }
}
```

</details>

<details>

  <summary>Button with Icon</summary>
<br>

**Import SCSS file**

[btnc__with-icons.scss](https://github.com/iuriiGav/gavryliuk-constructor/blob/master/wp-ig-components/scss/components/buttons/btnc/options/btnc__with-icons/btnc__with-icons.scss)

`@import './path/to/file/../node_modules/wp-ig-components/scss/components/buttons/btnc/options/btnc__with-icons/btnc__with-icons';`

**Options**

* Icon after the button text - use class `btnc__with-icon` and place svg icon after the text:

```
<button class="btnc btnc__with-icon">
    Send mail

    <svg xmlns="http://www.w3.org/2000/svg" height="24px" viewBox="0 0 24 24" width="24px" fill="#000000">
        <path d="M0 0h24v24H0V0z" fill="none" />
        <path d="M22 6c0-1.1-.9-2-2-2H4c-1.1 0-2 .9-2 2v12c0 1.1.9 2 2 2h16c1.1 0 2-.9 2-2V6zm-2 0l-8 5-8-5h16zm0 12H4V8l8 5 8-5v10z" />
    </svg>
</button>
```

* Icon before button text - use class `btnc__with-icon--before` and place svg icon before the text:

```
<button class="btnc btnc__with-icon btnc__with-icon--before">
    <svg xmlns="http://www.w3.org/2000/svg" height="24px" viewBox="0 0 24 24" width="24px" fill="#000000">
        <path d="M0 0h24v24H0V0z" fill="none" />
        <path d="M22 6c0-1.1-.9-2-2-2H4c-1.1 0-2 .9-2 2v12c0 1.1.9 2 2 2h16c1.1 0 2-.9 2-2V6zm-2 0l-8 5-8-5h16zm0 12H4V8l8 5 8-5v10z" />
    </svg>
    Send mail
</button>
```

Modify button background and text colors:

```
.btnc__with-icon {
    background-color: your-color;
    color: your-color-2;
    border: none;
}
```

</details>

<details>

  <summary>Button with Icon on Background</summary>
<br>

**Import SCSS file**

[btnc_with-icon-on-bg.scss](https://github.com/iuriiGav/gavryliuk-constructor/blob/master/wp-ig-components/scss/components/buttons/btnc/options/btnc__with-icons/btnc_with-icon-on-bg.scss)

`@import './path/to/file/../node_modules/wp-ig-components/scss/components/buttons/btnc/options/btnc__with-icons/btnc_with-icon-on-bg';`

**HTML Code:**

```
<button class="btnc btnc__with-icon-on-bg">
    Send mail
    <svg xmlns="http://www.w3.org/2000/svg" height="24px" viewBox="0 0 24 24" width="24px" fill="#000000">
        <path d="M0 0h24v24H0V0z" fill="none" />
        <path d="M22 6c0-1.1-.9-2-2-2H4c-1.1 0-2 .9-2 2v12c0 1.1.9 2 2 2h16c1.1 0 2-.9 2-2V6zm-2 0l-8 5-8-5h16zm0 12H4V8l8 5 8-5v10z" />
    </svg>
</button>
```

**Options:**

You can add all of the `btnc` sizes and shapes using `btnc--sm`, `btnc--pill` etc...

To customize button text, background and background of the icon, use this: 

```
  .btnc__with-icon-on-bg {
    color: your-color-1;
    background-color: your-color-2;
    &:after {
      background-color: darken(your-color-2, 20%);
    }
  }
```

**Show icon on the beginning of the button:**

Add class `btnc__with-icon-on-bg--start` after `btnc__with-icon-on-bg`;

_Adjust icon position if the text length throws it off targeting correct btn class, e.g:_

```
.btnc__with-icon-on-bg--start.btnc--xl svg {
    left: 5.7%;
}
```

**Remove background under the icon and leave a border before:**

Add `btnc__with-icon-on-bg--line-only` class after `btnc__with-icon-on-bg`



</details>


<details>

  <summary>Buttons With Icon Pushing Off Text On Hover</summary>

<br>

**Import SCSS file:** 

[btnc__icon-push.scss](https://github.com/iuriiGav/gavryliuk-constructor/blob/master/wp-ig-components/scss/components/buttons/btnc/options/btnc__with-icons/btnc__icon-push.scss)

`@import './path/to/file/../node_modules/wp-ig-components/scss/components/buttons/btnc/options/btnc__with-icons/btnc__icon-push';`

**HTML Code** 

Notice, text must be wrapped in a `<span>` tag.

```
<button class="btnc btnc__icon-push">
    <span>
    Send mail
    </span> 
    <svg xmlns="http://www.w3.org/2000/svg" height="24px" viewBox="0 0 24 24" width="24px" fill="#000000">
        <path d="M0 0h24v24H0V0z" fill="none" />
        <path d="M22 6c0-1.1-.9-2-2-2H4c-1.1 0-2 .9-2 2v12c0 1.1.9 2 2 2h16c1.1 0 2-.9 2-2V6zm-2 0l-8 5-8-5h16zm0 12H4V8l8 5 8-5v10z" />
    </svg>
</button>
```

**Customize text and background color:**

```
.btnc__icon-push {
  background-color: your-color;
  color: your-color-2;
  & svg {
    fill: your-color-2;
  }
}
```

**Options:**

Default behavior - icon pushes text from top to bottom. Change to push from left to right adding class `btnc__icon-push--vertical`;

</details>






<details>

  <summary>Buttons with arrows forward and back on hover</summary>

<br>

## Button 'Continue' (Arrow pointing right)

**HTML Code:**

```
<button class="btnc btnc--h__arrow-right btnc--h__arrow-right--lr">Continue
    <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24">
        <g data-name="Layer 2">
            <g data-name="arrow-circle-right">
                <rect width="14" height="14" transform="rotate(-90 12 12)" opacity="0" />
                <path d="M17 12v-.09a.88.88 0 0 0-.06-.28.72.72 0 0 0-.11-.19 1 1 0 0 0-.09-.13l-2.86-3a1 1 0 0 0-1.45 1.38L13.66 11H8a1 1 0 0 0 0 2h5.59l-1.3 1.29a1 1 0 0 0 0 1.42 1 1 0 0 0 1.42 0l3-3a1 1 0 0 0 .21-.32A1 1 0 0 0 17 12z" />
                <path d="M12 2a10 10 0 1 0 10 10A10 10 0 0 0 12 2zm0 18a8 8 0 1 1 8-8 8 8 0 0 1-8 8z" />
            </g>
        </g>
    </svg>
</button>
```

**Import SCSS file:**

[hover__arrows.scss](https://github.com/iuriiGav/gavryliuk-constructor/blob/master/wp-ig-components/scss/components/buttons/btnc/options/hover/hover__arrows.scss)

`@import './path/to/file/../node_modules/wp-ig-components/scss/components/buttons/btnc/options/hover/hover__arrows';` 



**Options:**

To enable this button, provide additional class to `button` tag:

* `btnc--h__arrow-right--lr` - arrow icon moves in from left to right (from btn center to the side);
* `btnc--h__arrow-right--rl` - arrow icon moves in from right to left (from outside the btn left to the side);



**Change arrow color:**
```
.btnc--h__arrow-right {
  background-color: your-color;
  color: your-color-2;
  border: none;
  & svg {
    fill: your-color-2;
  }
}
```

**Optional SVG's**

* Filled triangle

```
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24">
    <g data-name="Layer 2">
        <g data-name="arrow-right">
            <rect width="24" height="24" transform="rotate(180 12 12)" opacity="0" />
            <path d="M10.46 18a2.23 2.23 0 0 1-.91-.2 1.76 1.76 0 0 1-1.05-1.59V7.79A1.76 1.76 0 0 1 9.55 6.2a2.1 2.1 0 0 1 2.21.26l5.1 4.21a1.7 1.7 0 0 1 0 2.66l-5.1 4.21a2.06 2.06 0 0 1-1.3.46z" />
        </g>
    </g>
</svg>
```

* Triangle outline

```
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24">
    <g data-name="Layer 2">
        <g data-name="arrow-ios-forward">
            <rect width="24" height="24" transform="rotate(-90 12 12)" opacity="0" />
            <path d="M10 19a1 1 0 0 1-.64-.23 1 1 0 0 1-.13-1.41L13.71 12 9.39 6.63a1 1 0 0 1 .15-1.41 1 1 0 0 1 1.46.15l4.83 6a1 1 0 0 1 0 1.27l-5 6A1 1 0 0 1 10 19z" />
        </g>
    </g>
</svg>
```

* Arrow only

```
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24">
    <g data-name="Layer 2">
        <g data-name="arrow-forward">
            <rect width="24" height="24" transform="rotate(-90 12 12)" opacity="0" />
            <path d="M5 13h11.86l-3.63 4.36a1 1 0 0 0 1.54 1.28l5-6a1.19 1.19 0 0 0 .09-.15c0-.05.05-.08.07-.13A1 1 0 0 0 20 12a1 1 0 0 0-.07-.36c0-.05-.05-.08-.07-.13a1.19 1.19 0 0 0-.09-.15l-5-6A1 1 0 0 0 14 5a1 1 0 0 0-.64.23 1 1 0 0 0-.13 1.41L16.86 11H5a1 1 0 0 0 0 2z" />
        </g>
    </g>
</svg>
```

* Circled arrow (default)

```
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24">
    <g data-name="Layer 2">
        <g data-name="arrow-circle-right">
            <rect width="14" height="14" transform="rotate(-90 12 12)" opacity="0" />
            <path d="M17 12v-.09a.88.88 0 0 0-.06-.28.72.72 0 0 0-.11-.19 1 1 0 0 0-.09-.13l-2.86-3a1 1 0 0 0-1.45 1.38L13.66 11H8a1 1 0 0 0 0 2h5.59l-1.3 1.29a1 1 0 0 0 0 1.42 1 1 0 0 0 1.42 0l3-3a1 1 0 0 0 .21-.32A1 1 0 0 0 17 12z" />
            <path d="M12 2a10 10 0 1 0 10 10A10 10 0 0 0 12 2zm0 18a8 8 0 1 1 8-8 8 8 0 0 1-8 8z" />
        </g>
    </g>
</svg>
```

**Shorten HTML code by adding SVG file via function:**

Create a helper function `addBtnArrow` and add your chosen SVG code there:

```
<?php function addBtnArrow()
{
    echo  ' <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24">
                <g data-name="Layer 2">
                    <g data-name="arrow-forward">
                        <rect width="24" height="24" transform="rotate(-90 12 12)" opacity="0" />
                        <path d="M5 13h11.86l-3.63 4.36a1 1 0 0 0 1.54 1.28l5-6a1.19 1.19 0 0 0 .09-.15c0-.05.05-.08.07-.13A1 1 0 0 0 20 
                        12a1 1 0 0 0-.07-.36c0-.05-.05-.08-.07-.13a1.19 1.19 0 0 0-.09-.15l-5-6A1 1 0 0 0 14 5a1 1 0 0 0-.64.23 1 1 0 0 
                        0-.13 1.41L16.86 11H5a1 1 0 0 0 0 2z" />
                    </g>
                </g>
            </svg> ';
}
?>
```

Add the button to your HTML:

```
<button class="btnc btnc--pill  btnc--h__arrow-right btnc--h__arrow-right--lr">Continue
    <?php addBtnArrow() ?>
</button>
```




## Button 'Back' (Arrow pointing to the left)

**HTML Code:**

```
<button class="btnc btnc--pill  btnc--h__arrow-left btnc--h__arrow-left--rl">
    Back
    <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24">
        <g data-name="Layer 2">
            <g data-name="arrow-ios-forward">
                <rect width="24" height="24" transform="rotate(-90 12 12)" opacity="0" />
                <path d="M10 19a1 1 0 0 1-.64-.23 1 1 0 0 1-.13-1.41L13.71 12 9.39 6.63a1 1 0 0 1 .15-1.41 1 1 0 0 1 1.46.15l4.83 6a1 1 0 0 
                1 0 1.27l-5 6A1 1 0 0 1 10 19z" />
            </g>
        </g>
    </svg>
</button>
```

All the same options and SVG's as the button 'continue' just replate `right` with `left`



</details>





# Speciality Buttons
***

###  Button Hamburger General 
<details>

  <summary>Instructions</summary>

**Import SCSS File into your project**

[btn-hamburger__general.scss](https://github.com/iuriiGav/gavryliuk-constructor/blob/master/wp-ig-components/scss/components/buttons/btn-hamburger/btn-hamburger__general.scss)

`@import './path/to/file/../node_modules/wp-ig-components/scss/components/buttons/btn-hamburger/btn-hamburger__general';`

**Add this HTML code**
```
<div class="btn-hamburger__wrapper">
    <button class="btn-hamburger__general js--btn-hamburger-general js--main-nav-trigger" aria-label=”Open-the-menu” aria-expanded="false">
        <span class="js--sp-1"></span>
        <span class="js--sp-2"></span>
        <span class="js--sp-3"></span>
    </button>
</div>
```

Hide button on breakpoint:

Add this code into your custom CSS file:

```
.btn-hamburger__general {
    @include hidden;
    @media only screen and (max-width: $bp-lg) {
      @include visible(1);
    }
}
```

**Import JS Starter Functions to animate the button:**

[btn-hamburger-general.js](https://github.com/iuriiGav/gavryliuk-constructor/blob/master/wp-ig-components/js/global/buttons/btn-hamburger-general.js)

`import { animateHamburgerButton } from 'path/to/file/../node_modules/wp-ig-components/js/global/buttons/btn-hamburger-general';`
`animateHamburgerButton();`

**Customize button's color:**

```
.btn-hamburger__general {
  --btn-hamburger-general-span-color: white;
  --btn-hamburger-general-active: lightgray;
  --btn-hamburger-general-padding: 0 20px;
  --btn-hamburger-general-position-top: 5%;
  --btn-hamburger-general-position-right: 2%;
  --btn-hamburger-general-height: 36px;
  --btn-hamburger-general-width: 22px;
}
```


</details>

###  Button Hamburger - Middle Patty Sliding Off Screen on Click
<details>

  <summary>Instructions</summary>

<br>

**Import SCSS file:**

[btn-hamburger__middle-patty-sliding-off.scss](https://github.com/iuriiGav/gavryliuk-constructor/blob/master/wp-ig-components/scss/components/buttons/btn-hamburger/btn-hamburger__middle-patty-sliding-off.scss)

`@import './path/to/file/../node_modules/wp-ig-components/scss/components/buttons/btn-hamburger/btn-hamburger__middle-patty-sliding-off';`


**HTML Code:**

```
<button class="btn-hamburger__middle-patty-sliding-off" data-js-trigger="btn-hamburger-middle-sliding-off">
  <span></span>
  <span></span>
  <span></span>
</button>
```

**Import JS File**

[btn-hamburger__middle-patty-sliding-off.js](https://github.com/iuriiGav/gavryliuk-constructor/blob/master/wp-ig-components/js/global/buttons/btn-hamburger__middle-patty-sliding-off.js)

`import { registerButtonHamburgerMiddlePattySlidingOff } from './path/to/file/../node_modules/wp-ig-components/js/global/buttons/btn-hamburger__middle-patty-sliding-off'; `

**Customize button's color:**

```
.btn-hamburger__middle-patty-sliding-off{
  --btn-hamburger-middle-sliding-off: your-color;
  --btn-hamburger-middle-sliding-off-active: your-color-2;
}
```

</details>


###   Button Hamburger - Turns into an Arrow with a Ring Around
<details>

  <summary>Instructions</summary>
<br>

**Import SCSS file:**

[btn-hamburger__arrow-and-ring.scss](https://github.com/iuriiGav/gavryliuk-constructor/blob/master/wp-ig-components/scss/components/buttons/btn-hamburger/btn-hamburger__arrow-and-ring.scss)

`@import './path/to/file/../node_modules/wp-ig-components/scss/components/buttons/btn-hamburger/btn-hamburger__arrow-and-ring';`

**Add HTML code:**

```
<a class="btn-hamburger__arrow-and-ring btn-hamburger__arrow-and-ring--reverse text-replace" data-js-trigger="btn-hamburger-arrow-and-ring">
    Menu
    <span class="btn-hamburger__arrow-and-ring__icon" aria-hidden="true"></span>
    <svg viewBox="0 0 54 54" aria-hidden="true" class="btn-hamburger__arrow-and-ring__svg-container">
        <circle class="btn-hamburger__arrow-and-ring__circle" fill="transparent" stroke-width="1" cx="27" cy="27" r="25" stroke-dasharray="157 157" stroke-dashoffset="157"></circle>
    </svg>
</a>
```

Arrow can point both left and right. Default behavior is pointing left.

To reverse arrow, add class `btn-hamburger__arrow-and-ring--reverse` to `<a>` tag

`class="btn-hamburger__arrow-and-ring btn-hamburger__arrow-and-ring--reverse"`

**Import Starter Function to animate the button:**


[btn-hamburger__arrow-and-ring.js](https://github.com/iuriiGav/gavryliuk-constructor/blob/master/wp-ig-components/js/global/buttons/btn-hamburger__arrow-and-ring.js)

`import {animateHamburgerBtnArrowAndRing} from './path/to/file/../node_modules/wp-ig-components/js/global/buttons/btn-hamburger__arrow-and-ring';`

By default, function only animates the button, however you can pass the class name that is responsible 
for opening the navigation, if that is what this button is used for.

Example: `animateHamburgerBtnArrowAndRing('ig-fspnc-nav-is-open');`

**Customize button's colors:**

```
.btn-hamburger__arrow-and-ring {
--btn-hamburger-arrow-and-ring-background: your-color-1;
--btn-hamburger-arrow-and-ring-hamburger: your-color-2;
--btn-hamburger-arrow-and-ring-hover-circle: your-color-3;
}
```

</details>

###  Button Dropdown Arrow with 360 deg animation
<details>

  <summary>Instructions</summary>

**HTML Code:**

```

<a class="btn-dropdown__triangle-outline" data-js-trigger="btn-dropdown-indicator">
    <span class="btn-dropdown__triangle-outline__left-bar"></span>
    <span class="btn-dropdown__triangle-outline__right-bar"></span>
</a>

```

**Import SCSS file:**

[dropdown-arrow-icon.scss](https://github.com/iuriiGav/gavryliuk-constructor/blob/master/wp-ig-components/scss/components/buttons/dropdown-arrow-icon/dropdown-arrow-icon.scss)

`@import 'path/to/file/../node_modules/wp-ig-components/scss/components/buttons/dropdown-arrow-icon/dropdown-arrow-icon';`


Disable any css hover effects adding class `btn-dropdown__triangle-outline-noHover` to `<a>` tag: `class="ig-dropdown-arrow-icon btn-dropdown__triangle-outline-noHover"`

**Import JS file:** 

[dropdown-arrow-icon.js](https://github.com/iuriiGav/gavryliuk-constructor/blob/master/wp-ig-components/js/global/buttons/dropdown-arrow-icon.js)

Available functions: 

`import { animateArrowOnHover } from 'path/to/file/../node_modules/wp-ig-components/js/global/buttons/dropdown-arrow-icon';`

`animateArrowOnHover(hoverTarget)`

`import { animateArrowOnFocus } from 'path/to/file/../node_modules/wp-ig-components/js/global/buttons/dropdown-arrow-icon';`

`animateArrowOnFocus(focusTarget)`

`import { swapFocusHoverOnResize } from 'path/to/file/../node_modules/wp-ig-components/js/global/buttons/dropdown-arrow-icon';`

`swapFocusHoverOnResize(target, breakpoint)`

`import { animateArrowInDropdoenItem } from 'path/to/file/../node_modules/wp-ig-components/js/global/buttons/dropdown-arrow-icon';`

`animateArrowInDropdoenItem(navName, breakpoint)`

**Change button color:** 

```
.btn-dropdown__triangle-outline {
  --btn-dropdown-triangle-outline-color: your-color;
}
```


</details>


###  Button Close - In and Out Animation
<details>

  <summary>Instructions</summary>
<br>

**HTML Code:**

```
<a href="#" class="btn-close__in-and-out">
    <div class="btn-close__in-and-out__in">
        <div class="btn-close__in-and-out__block"></div>
        <div class="btn-close__in-and-out__block"></div>
    </div>
    <div class="btn-close__in-and-out__out">
        <div class="btn-close__in-and-out__block"></div>
        <div class="btn-close__in-and-out__block"></div>
    </div>
</a>
```

**Import SCSS file:**

[btn-close__in-and-out.scss](https://github.com/iuriiGav/gavryliuk-constructor/blob/master/wp-ig-components/scss/components/buttons/btn-close/btn-close__in-and-out.scss)

`@import 'path/to/file/../node_modules/wp-ig-components/scss/components/buttons/btn-close/btn-close__in-and-out';`

**Adjust the color:**

```
.btn-close__in-and-out {
  --btn-close-in-and-out-color: your-color;
}
```

</details>

###  Button Close - Gudzyk
<details>

  <summary>Instructions</summary>
<br>

**HTML Code:**

```
<button class="btn-close__gudzyk" title="Close" aria-live="polite" tabindex="0">
    <svg viewBox="0 0 1792 1792" style="display:block;height:22px;width:22px">
        <path d="M1490 1322q0 40-28 68l-136 136q-28 28-68 28t-68-28l-294-294-294 294q-28 28-68 28t-68-28l-136-136q-28-28-28-68t28-68l294-294-294-294q-28-28-28-68t28-68l136-136q28-28 68-28t68 28l294 294 294-294q28-28 68-28t68 28l136 136q28 28 28 68t-28 68l-294 294 294 294q28 28 28 68z"></path>
    </svg>
</button>
```

**Import SCSS file:**

[btn-close__gudzyk.scss](https://github.com/iuriiGav/gavryliuk-constructor/blob/master/wp-ig-components/scss/components/buttons/btn-close/btn-close__gudzyk.scss)

`@import 'path/to/file/../node_modules/wp-ig-components/scss/components/buttons/btn-close/btn-close__gudzyk';`

**Change colors using scss:**

```
.btn-close__gudzyk {
  --btn-gudzyk-background-color: your-color;
  --btn-gudzyk-icon-color: your-color-2;
}
```

Simply change places between `color` and `backgroud-color` on hover.




</details>