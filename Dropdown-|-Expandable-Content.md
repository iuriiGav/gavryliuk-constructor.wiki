<details>

  <summary>expand-content-v1</summary> <br>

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
    <div class="expand-content-v1__title-trigger" data-js-trigger="expand-content-v1-trigger">
        Expandable content 3
    </div>
    <div class="expand-content-v1__inner-content">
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
    <div class="expand-content-v1__title-trigger expand-content-v1__has-indicator" data-js-trigger="expand-content-v1-trigger">
        Expandable content 1
        <div class="expand-content-v1__expandable-indicator">
                <div class="btn-dropdown-swap-to-x__container ig-p-0">
                    <span class="btn-dropdown-swap-to-x__arrow"></span>
                </div>
        </div>
    </div>
    <div class="expand-content-v1__inner-content">
        <p>Lorem ipsum dolor sit amet consectetur adipisicing elit.</p>
    </div>
</div>
```

</details>