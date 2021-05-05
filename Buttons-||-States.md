# Hover

***

<details>

  <summary>Rectangular wrap</summary> <br>

**!!! Works ONLY with `btnc--square`**

**Import SCSS file:**

[btnc__h-rect.scss](https://github.com/iuriiGav/gavryliuk-constructor/blob/master/wp-ig-components/scss/components/buttons/btnc/states/hover/btnc__h-rect.scss)

`@import '../../../node_modules/wp-ig-components/wp-ig-components/scss/components/buttons/btnc/states/hover/btnc__h-rect';`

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

[btnc__h--rails.scss](https://github.com/iuriiGav/gavryliuk-constructor/blob/master/wp-ig-components/scss/components/buttons/btnc/states/hover/btnc__h--rails.scss)

`@import '../../../node_modules/wp-ig-components/wp-ig-components/scss/components/buttons/btnc/states/hover/btnc__h--rails';`

**Add class** `btnc__h--rails`

**Adjust rails colors:**

```
.btnc__h--rails {
    --btnc-h-rails-rail-color: your-color;
}
```

</details>