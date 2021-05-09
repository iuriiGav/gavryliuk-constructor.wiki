# Hover

***

_All `@import` links assume the that you import your file into this folder structure "ROOT-FOLDER/scss/ig-components-impoprts/ig-components-imports.scss"_

<details>

  <summary>2D</summary> <br>

`.hov__grow`

`@import "../../../node_modules/wp-ig-components/wp-ig-components/scss/components/buttons/states/hover/2d/hov-b__grow";` <br> <br>

`.hov__shrink`

`@import "../../../node_modules/wp-ig-components/wp-ig-components/scss/components/buttons/states/hover/2d/hov-b__shrink";`<br> <br>

`.hov__push`
 
`@import "../../../node_modules/wp-ig-components/wp-ig-components/scss/components/buttons/states/hover/2d/hov-b__push";`<br> <br>

`.hov__pop`

`@import "../../../node_modules/wp-ig-components/wp-ig-components/scss/components/buttons/states/hover/2d/hov-b__pop";`<br> <br>

`.hov__up`

`@import "../../../node_modules/wp-ig-components/wp-ig-components/scss/components/buttons/states/hover/2d/hov-b__up";`<br> <br>

`.hov__down`

`@import "../../../node_modules/wp-ig-components/wp-ig-components/scss/components/buttons/states/hover/2d/hov-b__down";`<br> <br>

`.hov__left`

`@import "../../../node_modules/wp-ig-components/wp-ig-components/scss/components/buttons/states/hover/2d/hov-b__left";`<br> <br>

`.hov__right`

`@import "../../../node_modules/wp-ig-components/wp-ig-components/scss/components/buttons/states/hover/2d/hov-b__right";`<br> <br>

`.hov__beat`

`@import "../../../node_modules/wp-ig-components/wp-ig-components/scss/components/buttons/states/hover/2d/hov-b__beat";`<br> <br>

`.hov__beat-grow`

`@import "../../../node_modules/wp-ig-components/wp-ig-components/scss/components/buttons/states/hover/2d/hov-b__beat-grow";`<br> <br>

`.hov__beat-shrink`

`@import "../../../node_modules/wp-ig-components/wp-ig-components/scss/components/buttons/states/hover/2d/hov-b__beat-shrink";`<br> <br>

`.hov__shake-x`

`@import "../../../node_modules/wp-ig-components/wp-ig-components/scss/components/buttons/states/hover/2d/hov-b__shake-x";`<br> <br>

`.hov__shake-y`

`@import "../../../node_modules/wp-ig-components/wp-ig-components/scss/components/buttons/states/hover/2d/hov-b__shake-y";`<br> <br>

`.hov__shake-x-top`

`@import "../../../node_modules/wp-ig-components/wp-ig-components/scss/components/buttons/states/hover/2d/hov-b__shake-x-top";`<br> <br>

`.hov__shake-x-bottom`

`@import "../../../node_modules/wp-ig-components/wp-ig-components/scss/components/buttons/states/hover/2d/hov-b__shake-x-bottom";`<br> <br>

`.hov__buzz`

`@import "../../../node_modules/wp-ig-components/wp-ig-components/scss/components/buttons/states/hover/2d/hov-b__buzz";`<br> <br>

`.hov__buzz-once`

`@import "../../../node_modules/wp-ig-components/wp-ig-components/scss/components/buttons/states/hover/2d/hov-b__buzz-once";`<br> <br>



***

</details>

<details>
  <summary>Background</summary> <br>

## Swap text and background colors:

1. Import hover mixin:

`@import "../../../node_modules/wp-ig-components/wp-ig-components/scss/components/buttons/states/hover/background/hov-b__c-swap";`


2. Create a class to swap the color: 

```
.hov-b__c-swap {
    @include hov-b__c-swap(color-1 ,color-2);
}
```

Here, `color-1` is a **__text color__**, and `color-2` is **_background color_**. Make as many classes as you need with this mixin to cover all your buttons.


***


## Background sliding in (_from top, bottom, left, right, center out, center in_)

1. Import hover mixin:

* `hov-b__cs--x` for sliding from left and right


`@import "../../../node_modules/wp-ig-components/wp-ig-components/scss/components/buttons/states/hover/background/hov-b__cs--x";`


* `hov-b__cs--y` for sliding from top to bottom

`@import "../../../node_modules/wp-ig-components/wp-ig-components/scss/components/buttons/states/hover/background/hov-b__cs--y";`


2. Create a class to activate the hover:

```
.hov-b__cs--right {
    
    @include hov-b__cs--x($color, $bg-color, 0, 50%);
}
.hov-b__cs--left {
    
    @include hov-b__cs--x($color, $bg-color, 100%, 50%);
}
.hov-b__cs--top {
    
    @include hov-b__cs--y($color, $bg-color, 50%, 0%);
}
.hov-b__cs--bottom {
    
    @include hov-b__cs--y($color, $bg-color, 50%, 100%);
}
.hov-b__cs--center-x {
    
    @include hov-b__cs--x($color, $bg-color, 50%, false);
}
.hov-b__cs--center-y {
    
    @include hov-b__cs--y($color, $bg-color, 50%, false);
}
```

Here change only `$color` (for text color) and `$bg-color` (for background color). Leave the percentages how they are for appropriate effect.


***


**To make background change from sides to the center:**

1. Import SCSS:

* For horizontal:

`@import "../../../node_modules/wp-ig-components/wp-ig-components/scss/components/buttons/states/hover/background/hov-b__sc--center-x--in";`

* For vertical:

`@import "../../../node_modules/wp-ig-components/wp-ig-components/scss/components/buttons/states/hover/background/hov-b__sc--center-y--in";`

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

`.hov-b__border-fade`

`@import "../../../node_modules/wp-ig-components/wp-ig-components/scss/components/buttons/states/hover/border/hov-b__border-fade";`

**Adjust border color:**

```
.hov-b__border-fade {
  --hov-border-fade-border-color: your-color;
}
```


***


`.hov-b__border-invert`

`@import "../../../node_modules/wp-ig-components/wp-ig-components/scss/components/buttons/states/hover/border/hov-b__border-invert";`

**Adjust colors**

```
.hov-b__border-invert {
  --hov-border-invert-bg-color: your-color-1;
  --hov-border-invert-text-color: your-color-2;
}
```


***

`.hov-b__border-frame`

`@import "../../../node_modules/wp-ig-components/wp-ig-components/scss/components/buttons/states/hover/border/hov-b__border-frame";`

**Adjust colors**

```
.hov-b__border-frame {
  --hov-border-frame-border-color: your-color;
}
```


***

`.hov-b__border-puff-out`

`@import "../../../node_modules/wp-ig-components/wp-ig-components/scss/components/buttons/states/hover/border/hov-b__border-puff-out";`


**Adjust colors**

```
.hov-b__border-puff-out {
  --hov-border-puff-out-color: your-color;
}

```


***

`.hov-b__border-puff-in`

`@import "../../../node_modules/wp-ig-components/wp-ig-components/scss/components/buttons/states/hover/border/hov-b__border-puff-in";`

**Adjust colors**

_Make the same color as button background_

```
.hov-b__border-puff-in {
  --hov-border-puff-in-color: your-color;
}

```


***

`.hov-b__border-out-out`


`@import "../../../node_modules/wp-ig-components/wp-ig-components/scss/components/buttons/states/hover/border/hov-b__border-out-out";`


**Adjust colors**

_Make the same color as button background_

```
.hov-b__border-out-out {
  --hov-border-out-out-color: your-color;
}

```

***

`.hov-b__border-out-in`


`@import "../../../node_modules/wp-ig-components/wp-ig-components/scss/components/buttons/states/hover/border/hov-b__border-out-in";`


**Adjust colors**

_Make the same color as button background_

```
.hov-b__border-out-in {
  --hov-border-out-in-color: your-color;
}

```


***

`.hov-b__border-rounder`


`@import "../../../node_modules/wp-ig-components/wp-ig-components/scss/components/buttons/states/hover/border/hov-b__border-rounder";`



***

`.hov-b__border-underline`

`@import "../../../node_modules/wp-ig-components/wp-ig-components/scss/components/buttons/states/hover/border/hov-b__border-underline";`

**This class takes a base** ` hov-b__border-underline` **and modifier** `hov-b__border-underline--fl`, `hov-b__border-underline--fc`, `hov-b__border-underline--fr`


**Adjust colors**

_Make the same color as button background_

```
.hov-b__border-underline {
  --hov-border-underline-color: your-color;
}

```


***


`.hov-b__border-overline`

`@import "../../../node_modules/wp-ig-components/wp-ig-components/scss/components/buttons/states/hover/border/hov-b__border-overline";`

**This class takes a base** ` hov-b__border-overline` **and modifier** `hov-b__border-overline--fl`, `hov-b__border-overline--fc`, `hov-b__border-overline--fr`

**Adjust colors**

_Make the same color as button background_

```
.hov-b__border-overline {
  --hov-border-overline-color: your-color;
}

```


***

`.hov-b__border-reveal`

`@import "../../../node_modules/wp-ig-components/wp-ig-components/scss/components/buttons/states/hover/border/hov-b__border-reveal";`

**This class takes a base** `hov-b__border-reveal` **and modifier** `hov-b__border-reveal--t`, `hov-b__border-reveal--b`


**Adjust colors**

_Make the same color as button background_

```
.hov-b__border-reveal {
  --hov-border-reveal-color: your-color-here;
}

```


***



</details>


<details>

  <summary>Uncategorized</summary> <br>

`.hov-b__bg-to-rails`

`@import "../../../node_modules/wp-ig-components/wp-ig-components/scss/components/buttons/states/hover/uncategorized/hov-b__bg-to-rails";`

**Adjust colors**

_you can use rgba colors to make change background opacity to one you need_

```
.hov-b__bg-to-rails {
  --hov-bg-to-rails-text-color: your-color;
  --hov-bg-to-rails-background-color: your-color-2;
  --hov-bg-to-rails-rails-color: your-color-3;
}
```


***

`.hov-b__bg-to-border`

`@import "../../../node_modules/wp-ig-components/wp-ig-components/scss/components/buttons/states/hover/uncategorized/hov-b__bg-to-border";`


**Adjust colors**

_you can use rgba colors to make change background opacity to one you need_

```
.hov-b__bg-to-border {
  --hov-bg-to-border-text-color: your-color;
  --hov-bg-to-border-background-color: your-color-2;
  --hov-bg-to-border-border-color: your-color-3;
}
```

***

`.hov-b__shadow-pop`

`@import "../../../node_modules/wp-ig-components/wp-ig-components/scss/components/buttons/states/hover/uncategorized/hov-b__shadow-pop";`

**Adjust colors**

_you can use rgba colors for shadow for better effect controlling opacity_

```
.hov-b__shadow-pop {
--hov-shadow-pop-bg-color: your-color;
--hov-shadow-pop-shadow-color: your-color-2;
}
```


***


`.hov-b__rails`

`@import "../../../node_modules/wp-ig-components/wp-ig-components/scss/components/buttons/states/hover/uncategorized/hov-b__rails";`



**Adjust rails colors:**

```
.hov-b__rails {
    --hov-rails-rail-color: your-color;
}
```


***


**!!! Works ONLY with `btnc--square`**

`.hov-b__rect`

**Import SCSS file:**



`@import "../../../node_modules/wp-ig-components/wp-ig-components/scss/components/buttons/states/hover/uncategorized/hov-b__rect";`



**Adjust color:**

```
.hov-b__rect {
  --btnc-h-rect-color: your-color;
}
```
**Adjust svg height if needed:**

```
.hov-b__rect {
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
.hov-b__rect:hover {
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





