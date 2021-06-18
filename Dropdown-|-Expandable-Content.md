<details>

  <summary>expand-content-v1 (deprecated js)</summary> <br>

_Note, this is for group of content that is similar size. When the content is expanded, it pushes the rest of the page's content down._

**Import SCSS:**

`@import "../../../node_modules/wp-ig-components/wp-ig-components/scss/components/dropdowns/expandable-content/expand-content-v1";`

**Adjust:**

```
.expand-content-v1__container {
    --expand-content-v1-container-width: 400px;
    --expand-content-v1-container-margins: 7px auto;
    --expand-content-v1-container-height: 69px;
    --expand-content-v1-container-shadow: 0 1px 2px rgba(0, 0, 0, 0.2);
    --expand-content-v1-title-trigger-padding: 24px;
    --expand-content-v1-title-trigger-bg-color: #6db2d1;
    --expand-content-v1-title-trigger-text-color: #fff;
    --expand-content-v1-inner-content-bg-color: #fff;
    --expand-content-v1-inner-content-text-color: #777;
    --expand-content-v1-inner-content-padding: 20px 20px 40px;
    --expand-content-v1-container-max-height: 1000px;
    --expand-content-v1-transition-duration: .55s;
   }
```


**Import JS:**

`import { expandContentV1 } from "../../../node_modules/wp-ig-components/wp-ig-components/js/global/dropdowns/expandable-content/expand-content-v1";`

**HTML Code:**

```
<div class="expand-content-v1__container">
    <button class="expand-content-v1__title-trigger expand-content-v1__has-indicator js--expand-content-v1-trigger" aria-expanded="false" aria-controls="sect1" id="expand-content-1">
        Expandable content 1
    </button>
    <div class="expand-content-v1__inner-content" id="sect1" role="region" aria-labelledby="expand-content-1">
        <p>Lorem ipsum dolor, sit amet consectetur adipisicing elit. Provident, aut?</p>
    </div>
</div>
```

**Optionally, you can add dropdown icon indicator:**

1. Add class `expand-content-v1__has-indicator` to `expand-content-v1__title-trigger`;

2. Copy one of the btn-dropdown from available options inside `expand-content-v1__title-trigger`;

3. Remove `data-js-trigger` from btn-dropdown;

4. Add appropriate classes, looking at the dropdown buttons code to make it change on expand open.

Example:

```
<div class="expand-content-v1__container">
    <button aria-expanded="false" aria-controls="sect1" id="expand-content-1" class="expand-content-v1__title-trigger expand-content-v1__has-indicator js--expand-content-v1-trigger">
        Expandable content 1
        <div class="expand-content-v1__expandable-indicator">
            <div class="btn-dropdown-swap-to-x__container ig-p-0">
                <span class="btn-dropdown-swap-to-x__arrow"></span>
            </div>
        </div>
    </button>
    <div id="sect1" role="region" aria-labelledby="expand-content-1" class="expand-content-v1__inner-content">
        <p>Lorem ipsum dolor sit amet consectetur adipisicing elit..</p>
    </div>
</div>
```

**Close other expanded items on focus out**

By default, when one expandable content is expanded and you click on the next one, all the sections stay expanded. If you want to **close other expanded section when the new one opens**, wrap all the `expand-content-v1__container` in a `div` with class `js--expand-content-v1-close-expanded-on-focus-out`.

By default, JS function is looking for items with class `js--expand-content-v1-trigger`. If you want to **create another group of expandable elements on the same page**, just replace `js--expand-content-v1-trigger` with custom value, e.g. `js--my-expandable-content`. Call a function passing `my-expandable-content` as a parameter: 

```
expandContentV1('js--my-expandable-content');
```

To prevent `js--expand-content-v1-close-expanded-on-focus-out` from influencing another groups and to create an independent group of expandable elements, just add another name (or false) as a function second parameter and then add this class to a div that is wrapping your group of expandable items: 

```
expandContentV1('js--my-expandable-content', 'js--second-group-collapse-neighbors');
```

</details>




<details>

  <summary>expand-content-v2</summary> <br>

_Note, this is for group of content that is similar size. When the content is expanded, it pushes the rest of the page's content down._

**Import SCSS:**

`@import "../../../node_modules/wp-ig-components/wp-ig-components/scss/components/dropdowns/expandable-content/expand-content-v2";`

**Adjust:**

```
.expand-content-v2__container {
  --expand-content-v2-container-margins: 40px auto;
  --expand-content-v2-container-width: 400px;
  --expand-content-v2-title-trigger-padding: 0 12px 16px;
  --expand-content-v2-title-trigger-margins: 0;
  --expand-content-v2-title-trigger-text-color: rgb(255, 255, 255);
  --expand-content-v2-title-trigger-opacity: 0.3;
  --expand-content-v2-border-bottom-color-rgb: 255, 255, 255;
  --expand-content-v2-title-trigger-border-bottom-opacity: 0.2;
  --expand-content-v2-title-trigger-border-bottom-on-hover-opacity: 0.4;
  --expand-content-v2-inner-content-padding: 0;
  --expand-content-v2-inner-content-margins: 0;
  --expand-content-v2-inner-content-border-bottom-opacity: 0.5;
  --expand-content-v2-inner-content-expanded-opacity: 0.6;
  --expand-content-v2-inner-content-expanded-max-height: 500px;
  --expand-content-v2-transition: 0.15s ease;
}
```


**Import JS:**

`import { expandContentV2 } from "../../../node_modules/wp-ig-components/wp-ig-components/js/global/dropdowns/expandable-content/expand-content-v2";`

**HTML Code:**

```
<div class="expand-content-v2__container" >
  <button class="expand-content-v2__title-trigger js--expand-content-v2-trigger" aria-expanded="false" aria-controls="sect-v2-1" id="expand-content-v2-1">
    Expandable Content 1
  </button>
  <p class="expand-content-v2__inner-content" id="sect-v2-1" role="region" aria-labelledby="expand-content-v2-1">
    Lorem, ipsum dolor sit amet
  </p>
</div>
```

**Optionally, you can add dropdown icon indicator:**


1. Copy one of the btn-dropdown from available options inside `expand-content-v1__title-trigger`;

2. Remove `data-js-trigger` from btn-dropdown;

3. Add appropriate classes, looking at the dropdown buttons code to make it change on expand open.

Example:

```
<div class="expand-content-v2__container" >
  <button aria-expanded="false" aria-controls="sect-v2-1" id="expand-content-v2-1" class="expand-content-v2__title-trigger js--expand-content-v2-trigger">
    Expandable Content 1
    <div class="btn-dropdown-transform-to-x__container">
      <span class="btn-dropdown-transform-to-x__arrow"></span>
    </div>
  </button>
  <p class="expand-content-v2__inner-content" id="sect-v2-1" role="region" aria-labelledby="expand-content-v2-1">
    Lorem, ipsum dolor sit amet.
  </p>
</div>
```

**Close other expanded items on focus out**

By default, when one expandable content is expanded and you click on the next one, all the sections stay expanded. If you want to **close other expanded section when the new one opens**, wrap all the `expand-content-v2__container` in a `div` with class `js--expand-content-v2-close-expanded-on-focus-out`.

By default, JS function is looking for items with class `js--expand-content-v2-trigger`. If you want to **create another group of expandable elements on the same page**, just replace `js--expand-content-v2-trigger` with custom value, e.g. `js--my-expandable-content`. Call a function passing `my-expandable-content` as a parameter: 

```
expandContentV2('js--my-expandable-content');
```

To prevent `js--expand-content-v2-close-expanded-on-focus-out` from influencing another groups and to create an independent group of expandable elements, just add another name (or false) as a function second parameter and then add this class to a div that is wrapping your group of expandable items: 

```
expandContentV2('js--my-expandable-content', false);
```

**Option - Add border to extendable content and push arrow button down:**

Wrap all the `expand-content-v2__container` in a `div` with a class `expand-content-v2__expanded-border`

Adjust border and padding:

```
.expand-content-v2__expanded-border {
  --expand-content-v2-expanded-border-border: 1px solid rgba(255, 255, 255, 0.5);
  --expand-content-v2-expanded-border-inner-content-padding: 1.3em 0.6em 0.6em 0.6em;
}
```

Push your chosen `btn-dropdown` down. Example:

```
.expand-content-v2__expanded-border {
  .expand-content-v2--active {
    & .btn-dropdown-transform-to-x__container {
      transform: translateY(48px);
      cursor: pointer;
    }
    & .btn-dropdown-transform-to-x__arrow {
      &:before {
        transform: translate(5px, 0);
      }
      &:after {
        transform: rotate(90deg) translate(5px, 0);
      }
    }
  }
}
```





</details>




<details>

  <summary>Card with expandable content - JS and HTML structure</summary> <br>


```
<section class="**js--front-page-composition-cards**">
    <div class="**js--card-collapse**">
        <div class="ig-card-comp__heading-section">
            <div class="ig-card-comp__date-place">
                <p class="ig-card-comp__date-place--date">
                    2020
                </p>
                <p class="ig-card-comp__date-place--place">
                    Latvia
                </p>
            </div>
            <p class="ig-card-comp__title">“Incessant Jealousy” for mixed choir</p>

            <div class="ig-card-comp__icon">
                <button class="btn-dropdown-transform-to-x__container **js--expand-comp-card-trigger**" aria-expanded="false" aria- 
                 controls="sect1" id="expand-content-1">
                    <span class="btn-dropdown-transform-to-x__arrow"></span>
                </button>
            </div>
        </div>


        <div class="ig-card-comp__content-container">
            <p class="ig-card-comp__inner-content js--card-collapse-expand">Lorem10000 Lorem ipsum dolor sit amet consectetur adipisicing 
            elit. Architecto numquam libero soluta eius ad, dignissimos quasi</p>
        </div>


    </div>
</section>
```

**HTML Structure Explained:**

1. `<section class="js--front-page-composition-cards"></section>`

This wrapper must be present, as it localizes the effect of the JS function. Pass this class (you can name it anything you want starting with `js--`) as the **first argument of the JS function**. 

2. `<div class="js--card-collapse"></div>`

This is the container of the whole card. This exact class `js--card-collapse` must be present for JS file to target correct expandable content elements.

3. `<button class="js--expand-comp-card-trigger"></button>`

Button, or any other element(icon, header, text etc) can become a trigger for opening the dropdown. **This is class (any name) is the second argument of the JS function.** For the best results, use a `<button>` tag as it comes included with accessible functionality and a response to the keyboard events which would need to be coded separately if button is not used. _If you would want to use a `<h1>` or `<span>` as a trigger, add the `<button class="js--expand-comp-card-trigger"></button>` and hide it from view with css. When you hear a click listener on the `<h1>` tag, trigger a click on the hidden button to trigger all of the pre-programmed functionality_

4. `<p class="js--card-collapse-expand"></p>`

This exact class `js--card-collapse-expand` must be present on the element which you want to hide and show on click (the parent of that element must have `overflow: hidden;` for it to work). 

5. `<button class="js--card-collapse-close-btn">Close</button>`

You can add class with this exact class `js--card-collapse-close-btn` inside your expandable content and it will trigger closing of the open dropdown element.

**!!Important**

If using an icon inside this button, make sure to add this snippet to this button's css class 

```
button.your-class > * {
  pointer-events: none;
}
```

This will make sure that `event.target` is always the button itself and not the icon, therefore the correct response will be triggered.



**Import JS function:**

Function takes these arguments:

1. `functionLimitingContainer` - string. **REQUIRED**. Name of the class that contains all of the cards of the group to localize the effect of the function to this group only.

2. expandContentTrigger - string. **REQUIRED**. Name of the class that is responsible for triggering dropdown show and hide functionality. For best results this class should be contained in a `<button>`. If you want to contain it in a different tag, read above HTML explanation for accessible trick. 

3. expandingClass - string. **REQUIRED**. Name of the class that makes the hidden content show.

4. onlyOneItemExpandedAtATime - boolean. OPTIONAL. **Default - `false`**. By default, when one expandable content is already open and you press the trigger to open another, multiple expanded contents are open. 

5. dropdownIconContainer - boolean. OPTIONAL. **Default - `false`**. By default, the function assumes that there isn't any dropdown indication button. If you add a dropdown indication button inside the `<button>` that needs to change its appearance when the dropdown content is expanded, pass the argument `true` and add a class that is responsible for changing the icon into the active state in the next argument. 

6. dropdownIconActiveClass - string. OPTIONAL **Default - `''`** Pass the class that makes the dropdown icon to change its appearance when the dropdown menu is expanded. 

Exmple:

```
  expandDropdownContentOnClick(
    'js--front-page-composition-cards',
    'js--expand-comp-card-trigger',
    "ig-card-comp__inner-content--open",
    false,
    "js--expand-comp-card-trigger",
    "btn-dropdown-transform-to-x__arrow--active"
  );
```

To add another group of dropdown menus, simply give a new group a unique wrapper passed in the first argument and call the function again passing a new group's container class.




</details>



