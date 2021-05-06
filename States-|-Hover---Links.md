
<details>
  <summary>Characters</summary> <br>

`.hov-l__char`

`@import "../../../node_modules/wp-ig-components/wp-ig-components/scss/states/hover/hover-links/hov-l__char";`


**Adjust colors**

_Give the characters you want to appear before and after link text on hover. Adjust left margin to make even spacing between character and text on both sides. Left margin must be in rem and negative_

```
.hov-l__char {
  --hov-l-char-content-left: '<';
  --hov-l-char-left-adjustment-margin-rem: -0.875rem;
  --hov-l-char-content-right: '>';
}

```


</details>

<details>
  <summary>Border</summary> <br>

`.hov-l__bb-up`

`@import "../../../node_modules/wp-ig-components/wp-ig-components/scss/states/hover/hover-links/hov-l__bb-up";`


**Adjust color and height**


```
.hov-l__bb-up {
  --hov-l-bb-up-border-color: your-color;
  --hov-l-bb-up-border-height: 4px;
}
```

***

`.hov-l__bb-down`

`@import "../../../node_modules/wp-ig-components/wp-ig-components/scss/states/hover/hover-links/hov-l__bb-down";`


**Adjust color and height**


```
.hov-l__bb-down {
--hov-l-bb-down-color: your-color;
--hov-l-bb-down-height: 4px;
}
```

***

`.hov-l__bld-down`

`@import "../../../node_modules/wp-ig-components/wp-ig-components/scss/states/hover/hover-links/hov-l__bld-down";`


**Adjust color**


```
.hov-l__bld-down {
--hov-l-bld-down-color: your-color;
}
```

**Adjust padding to make the border appealing**

Example:

```
.your-link {
       padding-top: .4em;
       padding-bottom: .4em;
       padding-left: 1em;
       padding-right: .2em;
       margin-left: -1em;
}
```


***

`.hov-l__brd-down`

`@import "../../../node_modules/wp-ig-components/wp-ig-components/scss/states/hover/hover-links/hov-l__brd-down";`


**Adjust color**


```
.hov-l__brd-down {
  --hov-l-brd-down-color: your-color;
}
```

**Adjust padding to make the border appealing**

Example:

```
.your-link {
       padding-top: .4em;
       padding-bottom: .4em;
       padding-left: .2em;
       padding-right: 1em;
}
```


***

`.hov-l__bbr-up`

`@import "../../../node_modules/wp-ig-components/wp-ig-components/scss/states/hover/hover-links/hov-l__bbr-up";`


**Adjust color**


```
.hov-l__bbr-up {
  --hov-l-bbr-up-color: your-color;
}
```

**Adjust padding to make the border appealing**

Example:

```
.your-link {
       padding-bottom: .4em;
       padding-left: .2em;
       padding-right: .5em;
       margin-bottom: -.4em;
}
```


***

`.hov-l__bbl-up`

`@import "../../../node_modules/wp-ig-components/wp-ig-components/scss/states/hover/hover-links/hov-l__bbl-up";`


**Adjust color**


```
.hov-l__bbl-up {
  --hov-l-bbl-up-color: your-color;
}
```

**Adjust padding to make the border appealing**

Example:

```
.your-link {
       padding-bottom: .4em;
       padding-left: .5em;
       padding-right: .2em;
       margin-bottom: -.4em;
}
```


***

`.hov-l__bbt-up`

`@import "../../../node_modules/wp-ig-components/wp-ig-components/scss/states/hover/hover-links/hov-l__bbt-up";`


**Adjust color and opacity**


```
.hov-l__bbt-up {
  --hov-l-bbt-up-color: your-color;
  --hov-l-bbt-up-opacity: 1;
}
```

**Adjust padding to make the border appealing**

Example:

```
.your-link {
           padding: .4em 0;
}
```

***

`.hov-l__btb-down`

`@import "../../../node_modules/wp-ig-components/wp-ig-components/scss/states/hover/hover-links/hov-l__btb-down";`


**Adjust color and opacity**


```
.hov-l__btb-down {
  --hov-l-btb-down-color: your-color;
  --hov-l-btb-down-opacity: 1;
}
```

**Adjust padding to make the border appealing**

Example:

```
.your-link {
           padding: .4em 0;
}
```

***

`.hov-l__b-full-zt`

`@import "../../../node_modules/wp-ig-components/wp-ig-components/scss/states/hover/hover-links/hov-l__b-full-zt";`


**Adjust border color, opacity and thinkness**


```
.hov-l__b-full-zt {
  --hov-l-b-full-zt-color-before-hover: your-color;
  --hov-l-b-full-zt-color-after-hover: your-color-2;
  --hov-l-b-full-zt-opacity-border-before-hover: 1;
  --hov-l-b-full-zt-opacity-border-after-hover: 1;
  --hov-l-b-full-zt-border-thickness: 3px;
}
```

**Adjust padding to make the border appealing**

Example:

```
.your-link {
           padding: .4em 1em;
}
```

***

`.hov-l__b-full-zb`

`@import "../../../node_modules/wp-ig-components/wp-ig-components/scss/states/hover/hover-links/hov-l__b-full-zb";`


**Adjust border color, opacity and thickness**


```
.hov-l__b-full-zb {
  --hov-l-b-full-zb-color-before-hover: your-color-1;
  --hov-l-b-full-zb-color-after-hover: your-color-2;
  --hov-l-b-full-zb-opacity-border-before-hover: 1;
  --hov-l-b-full-zb-opacity-border-after-hover: 1;
  --hov-l-b-full-zb-border-thickness: 3px;
}
```

**Adjust padding to make the border appealing**

Example:

```
.your-link {
           padding: .4em 1em;
}
```

***

`.hov-l__b-hidden-text`

`@import "../../../node_modules/wp-ig-components/wp-ig-components/scss/states/hover/hover-links/hov-l__b-hidden-text";`

**HTML Code:**

```
<a class="hov-l__b-hidden-text">
    <span>Link Text</span>
    <span class="hov-l__b-hidden-text__invisible">Extra info here</span>
</a>
```


**Adjust text and border color, bottom border spacing depending on font size and and top border thickness**


```
.hov-l__b-hidden-text {
--hov-l-b-hidden-text-invisible-el-color: your-color-1;
--hov-l-b-hidden-text-border-color: your-color-2;
--hov-l-b-hidden-text-bottom-border-spacing: 25px;
--hov-l-b-hidden-text-top-border-height-after-hover: 6px;
}
```



***

`.hov-l__bb-text-fill`

`@import "../../../node_modules/wp-ig-components/wp-ig-components/scss/states/hover/hover-links/hov-l__bb-text-fill";`

**HTML Code:**

```
<a class="hov-l__bb-text-fill" data-css-hov-l="hov-l__bb-text-fill">Link text</a>
```


**Adjust color and border thickness**


```
.hov-l__bb-text-fill {
--hov-l-bb-text-fill-color: your-color;
--hov-l-bb-text-fill-border-size: 2px;
}
```



***


</details>



