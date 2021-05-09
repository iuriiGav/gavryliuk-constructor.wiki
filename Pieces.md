# Elements 

***

<details>

  <summary>Dividers</summary><br>

`.divider-h`

`@import "../../../node_modules/wp-ig-components/wp-ig-components/scss/components/pieces/divider/divider-h.scss";`


**HTML Code for line:**

`<div class="divider-h"></div>`


**HTML Code for line with helper text:**

`<div class="divider-h"><span>Helper text</span></div>`

_Note, helper text **must** be wrapped in a `<span></span>` tag._

1. By default, text will appear underneath of the line. To make text be on top of the line use modifier:

`divider-h--b`. 

-----TIP---- Adjust position of the text under the line using text utility classes `ig-t-center`, `ig-t-right`, `ig-t-left`


2. Adjust the width of the line adding the width utility class: 

`ig-w-NUMBER` 

_Example: `<div class="divider-h ig-w-40"></div>`_

!!! _Note, the utility classes must be **imported** for this to work_

3. By default the line is horizontally centered. If you want to push it to the left or right, use margin utility class: 

* `ig-ml-0` - push to the left
* `ig-mr-0` - push to the right

!!! _Note, the utility classes must be **imported** for this to work_

**Adjust:**

```
.divider-h {
  --divider-h-border-size: 3px;
  --divider-h-border-color: #f1f1e6;
  --divider-h-margin-top-and-bottom: 0.5rem;
  --divider-h-line-opacity: 0.4;
  --divider-h-text-opacity: 0.6;
}
```


</details>