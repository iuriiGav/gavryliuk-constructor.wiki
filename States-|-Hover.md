# Hover

***

<details>

  <summary>2D</summary> <br>

`.hov__grow`

`@import '../../../node_modules/wp-ig-components/wp-ig-components/scss/states/hover/hover-2d-partials/hov__grow';` <br> <br>

`.hov__shrink`

`@import '../../../node_modules/wp-ig-components/wp-ig-components/scss/states/hover/hover-2d-partials/hov__shrink';`<br> <br>

`.hov__push`
 
`@import '../../../node_modules/wp-ig-components/wp-ig-components/scss/states/hover/hover-2d-partials/hov__push';`<br> <br>

`.hov__pop`

`@import '../../../node_modules/wp-ig-components/wp-ig-components/scss/states/hover/hover-2d-partials/hov__pop';`<br> <br>

`.hov__up`

`@import '../../../node_modules/wp-ig-components/wp-ig-components/scss/states/hover/hover-2d-partials/hov__up';`<br> <br>

`.hov__down`

`@import '../../../node_modules/wp-ig-components/wp-ig-components/scss/states/hover/hover-2d-partials/hov__down';`<br> <br>

`.hov__left`

`@import '../../../node_modules/wp-ig-components/wp-ig-components/scss/states/hover/hover-2d-partials/hov__left';`<br> <br>

`.hov__right`

`@import '../../../node_modules/wp-ig-components/wp-ig-components/scss/states/hover/hover-2d-partials/hov__right';`<br> <br>

`.hov__beat`

`@import '../../../node_modules/wp-ig-components/wp-ig-components/scss/states/hover/hover-2d-partials/hov__beat';`<br> <br>

`.hov__beat-grow`

`@import '../../../node_modules/wp-ig-components/wp-ig-components/scss/states/hover/hover-2d-partials/hov__beat-grow';`<br> <br>

`.hov__beat-shrink`

`@import '../../../node_modules/wp-ig-components/wp-ig-components/scss/states/hover/hover-2d-partials/hov__beat-shrink';`<br> <br>

`.hov__shake-x`

`@import '../../../node_modules/wp-ig-components/wp-ig-components/scss/states/hover/hover-2d-partials/hov__shake-x';`<br> <br>

`.hov__shake-y`

`@import '../../../node_modules/wp-ig-components/wp-ig-components/scss/states/hover/hover-2d-partials/hov__shake-y';`<br> <br>

`.hov__shake-x-top`

`@import '../../../node_modules/wp-ig-components/wp-ig-components/scss/states/hover/hover-2d-partials/hov__shake-x-top';`<br> <br>

`.hov__shake-x-bottom`

`@import '../../../node_modules/wp-ig-components/wp-ig-components/scss/states/hover/hover-2d-partials/hov__shake-x-bottom';`<br> <br>

`.hov__buzz`

`@import '../../../node_modules/wp-ig-components/wp-ig-components/scss/states/hover/hover-2d-partials/hov__buzz';`<br> <br>

`.hov__buzz-once`

`@import '../../../node_modules/wp-ig-components/wp-ig-components/scss/states/hover/hover-2d-partials/hov__buzz-once';`<br> <br>

### All effects in one file:

`@import '../../../node_modules/wp-ig-components/wp-ig-components/scss/states/hover/hover-2d-all';`

***

</details>

<details>
  <summary>Background</summary> <br>

## Swap text and background colors:

1. Import hover mixin:

`@import '../../../node_modules/wp-ig-components/wp-ig-components/scss/states/hover/hover-bg-partials/hov__c-swap';`


2. Create a class to swap the color: 

```
.hov__c-swap {
    @include hov__c-swap(color-1 ,color-2);
}
```

Here, `color-1` is a **__text color__**, and `color-2` is **_background color_**. Make as many classes as you need with this mixin to cover all your buttons.

## Background sliding in (_from top, bottom, left, right, center out, center in_)

1. Import hover mixin:

* `hov__cs--x` for sliding from left and right


`@import '../../../node_modules/wp-ig-components/wp-ig-components/scss/states/hover/hover-bg-partials/hov__cs--x';`


* `hov__cs--y` for sliding from top to bottom

`@import "../../../node_modules/wp-ig-components/wp-ig-components/scss/states/hover/hover-bg-partials/hov__cs--y";`

2. Create a class to activate the hover:

```
.hov__cs--right {
    
    @include hov__cs--x($color, $bg-color, 0, 50%);
}
.hov__cs--left {
    
    @include hov__cs--x($color, $bg-color, 100%, 50%);
}
.hov__cs--top {
    
    @include hov__cs--y($color, $bg-color, 50%, 0%);
}
.hov__cs--bottom {
    
    @include hov__cs--y($color, $bg-color, 50%, 100%);
}
.hov__cs--center-x {
    
    @include hov__cs--x($color, $bg-color, 50%, false);
}
.hov__cs--center-y {
    
    @include hov__cs--y($color, $bg-color, 50%, false);
}
```

Here change only `$color` (for text color) and `$bg-color` (for background color). Leave the percentages how they are for appropriate effect.

**To make background change from sides to the center:**

1. Import SCSS:

* For horizontal:

`@import "../../../node_modules/wp-ig-components/wp-ig-components/scss/states/hover/hover-bg-partials/hov__sc--center-x--in";`

* For vertical:

`@import "../../../node_modules/wp-ig-components/wp-ig-components/scss/states/hover/hover-bg-partials/hov__sc--center-y--in";`

2. Activate this mixin in a class:

```
.hov__cs--center-y--in {
    
    @include hov__cs--y--in(text-color, bg-before-hover, bg-after-hover, 50%, false);
}


.hov__cs--center-x--in {
    
    @include hov__cs--x--in(text-color, bg-before-hover, bg-after-hover, 50%, false);
}
```


</details>

<details>
  <summary>Border</summary> <br>

`.hov__border-fade`

`@import "../../../node_modules/wp-ig-components/wp-ig-components/scss/states/hover/hover-border-partials/hov__border-fade";`

**Adjust border color:**

```
.hov__border-fade {
  --hov-border-fade-border-color: your-color;
}
```


***


`.hov__border-invert`

`@import "../../../node_modules/wp-ig-components/wp-ig-components/scss/states/hover/hover-border-partials/hov__border-invert";`

**Adjust colors**

```
.hov__border-invert {
  --hov-border-invert-bg-color: your-color-1;
  --hov-border-invert-text-color: your-color-2;
}
```


***

`.hov__border-frame`

`@import "../../../node_modules/wp-ig-components/wp-ig-components/scss/states/hover/hover-border-partials/hov__border-frame";`

**Adjust colors**

```
.hov__border-frame {
  --hov-border-frame-border-color: your-color;
}
```


***

`.hov__border-puff-out`

`@import "../../../node_modules/wp-ig-components/wp-ig-components/scss/states/hover/hover-border-partials/hov__border-puff-out";`


**Adjust colors**

```
.hov__border-puff-out {
  --hov-border-puff-out-color: your-color;
}

```


***

`.hov__border-puff-in`

`@import "../../../node_modules/wp-ig-components/wp-ig-components/scss/states/hover/hover-border-partials/hov__border-puff-in";`

**Adjust colors**

_Make the same color as button background_

```
.hov__border-puff-in {
  --hov-border-puff-in-color: your-color;
}

```


***

`.hov__border-out-out`


`@import "../../../node_modules/wp-ig-components/wp-ig-components/scss/states/hover/hover-border-partials/hov__border-out-out";`


**Adjust colors**

_Make the same color as button background_

```
.hov__border-out-out {
  --hov-border-out-out-color: your-color;
}

```

***

`.hov__border-out-in`


`@import "../../../node_modules/wp-ig-components/wp-ig-components/scss/states/hover/hover-border-partials/hov__border-out-in";`


**Adjust colors**

_Make the same color as button background_

```
.hov__border-out-in {
  --hov-border-out-in-color: your-color;
}

```


***

`.hov__border-rounder`


`@import "../../../node_modules/wp-ig-components/wp-ig-components/scss/states/hover/hover-border-partials/hov__border-rounder";`



***

`.hov__border-underline`

`@import "../../../node_modules/wp-ig-components/wp-ig-components/scss/states/hover/hover-border-partials/hov__border-underline";`

**This class takes a base** ` hov__border-underline` **and modifier** `hov__border-underline--fl`, `hov__border-underline--fc`, `hov__border-underline--fr`


**Adjust colors**

_Make the same color as button background_

```
.hov__border-underline {
  --hov-border-underline-color: your-color;
}

```


***


`.hov__border-overline`

`@import "../../../node_modules/wp-ig-components/wp-ig-components/scss/states/hover/hover-border-partials/hov__border-overline";`

**This class takes a base** ` hov__border-overline` **and modifier** `hov__border-overline--fl`, `hov__border-overline--fc`, `hov__border-overline--fr`

**Adjust colors**

_Make the same color as button background_

```
.hov__border-overline {
  --hov-border-overline-color: your-color;
}

```


***

`.hov__border-reveal`

`@import "../../../node_modules/wp-ig-components/wp-ig-components/scss/states/hover/hover-border-partials/hov__border-reveal";`

**This class takes a base** `hov__border-reveal` **and modifier** `hov__border-reveal--t`, `hov__border-reveal--b`


**Adjust colors**

_Make the same color as button background_

```
.hov__border-reveal {
  --hov-border-reveal-color: your-color-here;
}

```


***



</details>


<details>

  <summary>Uncategorized</summary> <br>

`.hov__bg-to-rails`

`@import "../../../node_modules/wp-ig-components/wp-ig-components/scss/states/hover/hover-uncat/hov__bg-to-rails";`

**Adjust colors**

_you can use rgba colors to make change background opacity to one you need_

```
.hov__bg-to-rails {
  --hov-bg-to-rails-text-color: your-color;
  --hov-bg-to-rails-background-color: your-color-2;
  --hov-bg-to-rails-rails-color: your-color-3;
}
```


***

`.hov__bg-to-border`

`@import "../../../node_modules/wp-ig-components/wp-ig-components/scss/states/hover/hover-uncat/hov__bg-to-border";`


**Adjust colors**

_you can use rgba colors to make change background opacity to one you need_

```
.hov__bg-to-border {
  --hov-bg-to-border-text-color: your-color;
  --hov-bg-to-border-background-color: your-color-2;
  --hov-bg-to-border-border-color: your-color-3;
}
```

***

`.hov__shadow-pop`

`@import "../../../node_modules/wp-ig-components/wp-ig-components/scss/states/hover/hover-uncat/hov__shadow-pop";`

**Adjust colors**

_you can use rgba colors for shadow for better effect controlling opacity_

```
.hov__shadow-pop {
--hov-shadow-pop-bg-color: your-color;
--hov-shadow-pop-shadow-color: your-color-2;
}
```


</details>


<details>
  <summary>Rectangular wrap</summary> <br>

**!!! Works ONLY with `btnc--square`**

**Import SCSS file:**

[btnc__h-rect.scss](https://github.com/iuriiGav/gavryliuk-constructor/blob/master/wp-ig-components/scss/states/hover/btnc__h-rect.scss)

`@import '../../../node_modules/wp-ig-components/wp-ig-components/scss/states/hover/btnc__h-rect';`

**Add class** `btnc__h--rect`

**Adjust color:**

```
.btnc__h--rect {
--btnc-h-rect-color: #fff;
}
```
**Adjust svg height if needed:**

```
.btnc__h--rect {
  &.btnc {
    svg {
      height: 2.2rem;
    }
  }

  &.btnc--sm {
    svg {
      height: 1.8rem;
    }
  }
  &.btnc--lg {
    svg {
      height: 2.9rem;
    }
  }
  &.btnc--xl {
    svg {
      height: 3.2rem;
    }
  }
  &.btnc--xxl {
    svg {
      height: 4.6rem;
    }
  }
}
```

**Adjust the stroke on hover** (_adjust second number in stroke-dasharray_):

```
.btnc__h--rect:hover {
  &.btnc svg rect {
    stroke-dasharray: 15, 140;
  }
  &.btnc--sm svg rect {
    stroke-dasharray: 15, 120;
  }
  &.btnc--lg svg rect {
    stroke-dasharray: 15, 100;
  }
  &.btnc--xl svg rect {
    stroke-dasharray: 15, 250;
  }
  &.btnc--xxl svg rect {
    stroke-dasharray: 15, 390;
  }
}
```




</details>

<details>

  <summary>Rails</summary> <br>

**Import SCSS file:**

[btnc__h--rails.scss](https://github.com/iuriiGav/gavryliuk-constructor/blob/master/wp-ig-components/scss/states/hover/btnc__h--rails.scss)

`@import '../../../node_modules/wp-ig-components/wp-ig-components/scss/states/hover/btnc__h--rails';`

**Add class** `btnc__h--rails`

**Adjust rails colors:**

```
.btnc__h--rails {
    --btnc-h-rails-rail-color: your-color;
}
```

</details>
