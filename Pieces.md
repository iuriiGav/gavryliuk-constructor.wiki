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


<details>

  <summary>Shadows</summary><br>

`.shadowc`

`@import "../../../node_modules/wp-ig-components/wp-ig-components/scss/components/pieces/shadows/shadowc";`

**HTML Code**

`<div class="card shadowc"></div>`

This elements takes a base class `shadowc` and modifiers:

1. Size

* shadowc--subtle - shadow subtle (smaller than small)
* shadowc--sm - shadow small
* shadowc--md - shadow medium
* shadowc--lg - shadow large
* shadowc--xl - shadow extra large
* shadowc--xxl - shadow huge

2. Light/dark
* shadowc--light - shadow lighter

_Default shadow is dark_

3. Enable shadow grow on hover:

`shadowc__h`

**Example:**
`<div class="shadowc shadowc--md shadowc__h shadowc--light"></div>`


4. Adjust look:


<details>

  <summary>--------------------Adjust shadows--------------------</summary><br>

**Shadow color**(_must be RGB_)
```
.shadowc {
  --shadowc-1-color-rgb: 0, 0, 0;
  --shadowc-2-color-rgb: 0, 0, 0;

  &.shadowc--light {
    --shadowc-1-color-rgb: 59, 59, 59;
    --shadowc-2-color-rgb: 59, 59, 59;
  }
}
```

**Shadow hover transition:**

```
.shadowc__h__transition {
  --shadowc-h-transition-speed: 0.3s;
  --shadowc-h-transition-cb: cubic-bezier(0.25, 0.8, 0.25, 1);
}
```
**Shadow's offset-x | offset-y | blur-radius and opacity**


```
.shadowc--subtle {
  --shadowc-subtle-1-xyr: 0 3px 1px -2px;
  --shadowc-subtle-1-opacity: 0.2;
  --shadowc-subtle-2-xyr: 0 2px 2px 0;
  --shadowc-subtle-2-opacity: 0.14;
  --shadowc-subtle-3-xyr: 0 1px 5px 0;
  --shadowc-subtle-3-opacity: 0.12;
}

.shadowc--sm {
  --shadowc-sm-1-xyr: 0 1px 3px;
  --shadowc-sm-1-opacity: 0.12;
  --shadowc-sm-2-xyr: 0 1px 3px;
  --shadowc-sm-2-opacity: 0.24;
}

.shadowc--md {
  --shadowc-md-1-xyr: 0 3px 6px;
  --shadowc-md-1-opacity: 0.16;
  --shadowc-md-2-xyr: 0 3px 6px;
  --shadowc-md-2-opacity: 0.23;
}

.shadowc--lg {
  --shadowc-lg-1-xyr: 0 10px 20px;
  --shadowc-lg-1-opacity: 0.19;
  --shadowc-lg-2-xyr: 0 6px 6px;
  --shadowc-lg-2-opacity: 0.23;
}

.shadowc--xl {
  --shadowc-xl-1-xyr: 0 14px 28px;
  --shadowc-xl-1-opacity: 0.45;
  --shadowc-xl-2-xyr: 0 10px 10px;
  --shadowc-xl-2-opacity: 0.22;
}

.shadowc--xxl {
  --shadowc-xxl-1-xyr: 0 19px 38px;
  --shadowc-xxl-2-xyr: 0 15px 12px;
  --shadowc-xxl-1-opacity: 0.3;
  --shadowc-xxl-2-opacity: 0.22;
}
```

**Shadow's offset-x | offset-y | blur-radius and opacity on hover**

```

.shadowc__h--subtle {
  --shadowc-h-subtle-1-xyr: 0 3px 1px -2px;
  --shadowc-h-subtle-1-opacity: 0.2;
  --shadowc-h-subtle-2-xyr: 0 2px 2px 0;
  --shadowc-h-subtle-2-opacity: 0.14;
  --shadowc-h-subtle-3-xyr: 0 1px 5px 0;
  --shadowc-h-subtle-3-opacity: 0.12;
}

.shadowc__h--sm {
  --shadowc-h-sm-1-xyr: 0 1px 3px;
  --shadowc-h-sm-1-opacity: 0.12;
  --shadowc-h-sm-2-xyr: 0 1px 3px;
  --shadowc-h-sm-2-opacity: 0.24;
}

.shadowc__h--md {
  --shadowc-h-md-1-xyr: 0 3px 6px;
  --shadowc-h-md-1-opacity: 0.16;
  --shadowc-h-md-2-xyr: 0 3px 6px;
  --shadowc-h-md-2-opacity: 0.23;
}

.shadowc__h--lg {
  --shadowc-h-lg-1-xyr: 0 10px 20px;
  --shadowc-h-lg-1-opacity: 0.19;
  --shadowc-h-lg-2-xyr: 0 6px 6px;
  --shadowc-h-lg-2-opacity: 0.23;
}

.shadowc__h--xl {
  --shadowc-h-xl-1-xyr: 0 14px 28px;
  --shadowc-h-xl-1-opacity: 0.45;
  --shadowc-h-xl-2-xyr: 0 10px 10px;
  --shadowc-h-xl-2-opacity: 0.22;
}

.shadowc__h--xxl {
  --shadowc--xxl-1-xyr: 0 19px 38px;
  --shadowc--xxl-1-opacity: 0.3;
  --shadowc--xxl-2-xyr: 0 15px 12px;
  --shadowc--xxl-2-opacity: 0.22;
}
```


</details>


</details>