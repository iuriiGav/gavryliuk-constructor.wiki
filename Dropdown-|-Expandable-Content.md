<details>

  <summary>expand-content-v1</summary>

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

</details>