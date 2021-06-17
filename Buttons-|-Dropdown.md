## Buttons Dropdown 

<details>

  <summary>btn-dropdown-transform-x-to-up</summary>



**Import SCSS:**


`@import "../../../node_modules/wp-ig-components/wp-ig-components/scss/components/buttons/btn-dropdown/btn-dropdown-transform-x-to-up";`

**Adjust:**

```
.btn-dropdown-transform-x-to-up__container {
--btn-dropdown-transform-x-to-up-padding: 1rem;
}

.btn-dropdown-transform-x-to-up__arrow {
--btn-dropdown-transform-x-to-up-arrow-color: #fff;
--btn-dropdown-transform-x-to-up-arrow-height: 3px;
}
```

_Note, arrow height range is between 2px and 4px._


**Import JS:**

`import { btnDropdownTransformXToUp } from "../../../node_modules/wp-ig-components/wp-ig-components/js/global/buttons/btn-dropdown/btn-dropdown-transform-x-to-up";`

You can call the function as is, without providing any arguments. But you have options: 

Arguments:

1. Boolean - if set to `true`, will close other open buttons of the same group, when you press on one. Default is `false`  

2. String - btnTriggerClass. Default set to `'js--btn-dropdown-trigger-transform-x-to-up'`, if you want to create a different group, set this value to your custom choice and change that value in your html code btn-dropdown container. Example: `div class="btn-dropdown-transform-x-to-up__container js--btn-dropdown-trigger--custom">....</div>` .

3. String - activation class. Default set to `btn-dropdown-transform-x-to-up__arrow--active`

Example: 

```
btnDropdownTransformXToUp(true, 'js--btn-dropdown-trigger--custom');
```


**HTML Code:**

```
<button aria-expanded="false" id="btn-dropdown-transform-x-to-up" class="btn-dropdown-transform-x-to-up__container js--btn-dropdown-trigger-transform-x-to-up">
    <span class="btn-dropdown-transform-x-to-up__arrow"></span>
</button>

<div aria-labelledby="btn-dropdown-transform-x-to-up">...content....</div>
```


You can add a circle around the dropdown icon on hover wrapping `btn-dropdown-transform-x-to-up__container` in a `div` with a class `btn-dropdown-transform-x-to-up__hover-circle`:

```
<div class="btn-dropdown-transform-x-to-up__hover-circle">
     <button aria-expanded="false" id="btn-dropdown-transform-x-to-up" class="btn-dropdown-transform-x-to-up__container js--btn-dropdown- 
     trigger-transform-x-to-up">
         <span class="btn-dropdown-transform-x-to-up__arrow"></span>
     </button>
</div>
```

**Adjust color of background on hover:**

```
.btn-dropdown-transform-x-to-up__hover-circle {
  --btn-dropdown-transform-x-to-up-hover-circle-color: rgba(168, 168, 168, 0.2);
}
```




</details>




<details>

  <summary>btn-dropdown-transform-to-x</summary>



**Import SCSS:**


`@import "../../../node_modules/wp-ig-components/wp-ig-components/scss/components/buttons/btn-dropdown/btn-dropdown-transform-to-x";`

**Adjust:**

```
.btn-dropdown-transform-to-x__container {
  --btn-dropdown-transform-to-x-padding: .6rem .6rem .8rem 1rem;
}

.btn-dropdown-transform-to-x__arrow {
  --btn-dropdown-transform-to-x-arrow-color: #fff;
  --btn-dropdown-transform-to-x-arrow-height: 3px;
}
```

_Note, arrow height range is between 2px and 4px._


**Import JS:**

`import { btnDropdownTransformToX } from "../../../node_modules/wp-ig-components/wp-ig-components/js/global/buttons/btn-dropdown/btn-dropdown-transform-to-x";`

You can call the function as is, without providing any arguments. But you have options: 

Arguments:

1. Boolean - if set to `true`, will close other open buttons of the same group, when you press on one. Default is `false`  

2. String - btnTriggerClass. Default set to `'js--btn-dropdown-trigger-transform-to-x'`, if you want to create a different group, set this value to your custom choice and change that value in your html code btn-dropdown container. Example: `div class="btn-dropdown-transform-to-x__container js--btn-dropdown-trigger-custom">....</div>` .


3. String - activation class. Default set to `btn-dropdown-transform-to-x__arrow--active`

Example: 

```
btnDropdownTransformToX(true, 'js--btn-dropdown-trigger-custom');
```


**HTML Code:**

```
<button aria-expanded="false" id="btn-dropdown-transform-to-x" class="btn-dropdown-transform-to-x__container js--btn-dropdown-trigger-transform-to-x">
    <span class="btn-dropdown-transform-to-x__arrow"></span>
</button>

<div aria-labelledby="btn-dropdown-transform-to-x">...content...</div>
```

You can add a circle around the dropdown icon on hover wrapping `btn-dropdown-transform-to-x__container` in a `div` with a class `btn-dropdown-transform-to-x__hover-circle`:


```
<div class="btn-dropdown-transform-to-x__hover-circle">
     <button aria-expanded="false" id="btn-dropdown-transform-to-x" class="btn-dropdown-transform-to-x__container js--btn-dropdown-trigger- 
     transform-to-x">
         <span class="btn-dropdown-transform-to-x__arrow"></span>
     </button>
</div>
```

**Adjust color of background on hover:**

```
.btn-dropdown-transform-to-x__hover-circle {
--btn-dropdown-transform-to-x-hover-circle-color: rgba(168, 168, 168, 0.2);
}
```

</details>

<details>

  <summary>btn-dropdown-swap-to-x</summary>



**Import SCSS:**


`@import "../../../node_modules/wp-ig-components/wp-ig-components/scss/components/buttons/btn-dropdown/btn-dropdown-swap-to-x.scss";`

**Adjust:**

```
.btn-dropdown-swap-to-x__container {
--btn-dropdown-swap-to-x-padding: .6rem .7rem .8rem 1rem;
}

.btn-dropdown-swap-to-x__arrow {
    --btn-dropdown-swap-to-x-arrow-color: #fff;
    --btn-dropdown-swap-to-x-arrow-height: 2px; 
}
```

_Note, arrow height range is between 2px and 4px._


**Import JS:**

`import { btnDropdownSwapToX } from "../../../node_modules/wp-ig-components/wp-ig-components/js/global/buttons/btn-dropdown/btn-dropdown-swap-to-x";`

You can call the function as is, without providing any arguments. But you have options: 

Arguments:

1. Boolean - if set to `true`, will close other open buttons of the same group, when you press on one. Default is `false`  

2. String - btnTriggerClass. Default set to `'js--btn-dropdown-trigger-swap-to-x'`, if you want to create a different group, set this value to your custom choice and change that value in your html code btn-dropdown container. Example: `div class="btn-dropdown-swap-to-x__container js--btn-dropdown-trigger-custom">....</div>` .

3. String - activation class. Default set to `btn-dropdown-swap-to-x--active`

Example: 

```
btnDropdownSwapToX(true, 'js--btn-dropdown-trigger-custom');
```


**HTML Code:**

```
<button aria-expanded="false" id="btn-dropdown-swap-to-x" class="btn-dropdown-swap-to-x__container js--btn-dropdown-trigger-swap-to-x">
    <span class="btn-dropdown-swap-to-x__arrow"></span>
</button>

<div aria-labelledby="btn-dropdown-swap-to-x"></div>
```

You can add a circle around the dropdown icon on hover wrapping `btn-dropdown-swap-to-x__container` in a `div` with a class `btn-dropdown-swap-to-x__hover-circle`:


```
<div class="btn-dropdown-swap-to-x__hover-circle">
    <button aria-expanded="false" id="btn-dropdown-swap-to-x" class="btn-dropdown-swap-to-x__container js--btn-dropdown-trigger-swap-to-x">
        <span class="btn-dropdown-swap-to-x__arrow"></span>
    </button>
</div>
```

**Adjust color of background on hover:**

```
.btn-dropdown-swap-to-x__hover-circle {
  --btn-dropdown-swap-to-x-hover-circle-color: rgba(168, 168, 168, 0.2);
}
```

</details>





<details>

  <summary>btn-dropdown-active-reverse</summary>



**Import SCSS:**


`@import "../../../node_modules/wp-ig-components/wp-ig-components/scss/components/buttons/btn-dropdown/btn-dropdown-active-reverse";`

**Adjust:**

```
.btn-dropdown-active-reverse__container {
  --btn-dropdown-active-reverse-padding: 0.4rem 1.6rem 1.2rem 1rem;
  --btn-dropdown-active-reverse-height: 15px;
  --btn-dropdown-active-reverse-width: 25px;
  --btn-dropdown-active-reverse-border-bottom-size: 12px;
  --btn-dropdown-active-reverse-right-el-left: 7px;
}

.btn-dropdown-active-reverse__arrow {
  --btn-dropdown-active-reverse-arrow-color: #fff;
  --btn-dropdown-active-reverse-arrow-width: 3px;
  --btn-dropdown-active-reverse-transition: all 0.5s cubic-bezier(0.25, 1.7, 0.35, 0.8);
}
```

By adjusting `  --btn-dropdown-active-reverse-border-bottom-size: 7px; --btn-dropdown-active-reverse-right-el-left: 1px;` you can change the size of the dropdown icon.

_Note, arrow width range is between 2px and 4px._

To animate arrow in a low motion style use this: `--btn-dropdown-active-reverse-transition: transform 0.5s cubic-bezier(0.8, 0.2, 0.5, 0.1)`


**Import JS:**

`import { btnDropdownActiveReverse } from "../../../node_modules/wp-ig-components/wp-ig-components/js/global/buttons/btn-dropdown/btn-dropdown-active-reverse";`

You can call the function as is, without providing any arguments. But you have options: 

Arguments:

1. Boolean - if set to `true`, will close other open buttons of the same group, when you press on one. Default is `false`  

2. String - btnTriggerClass. Default set to `'js--btn-dropdown-trigger-active-reverse'`, if you want to create a different group, set this value to your custom choice and change that value in your html code btn-dropdown container. Example: `div class="btn-dropdown-active-reverse__container js--btn-dropdown-trigger--custom">....</div>` .

3. String - activation class. Default set to `btn-dropdown-active-reverse--active`

Example: 

```
btnDropdownActiveReverse(true, 'js--btn-dropdown-trigger--custom');
```

**HTML Code:**

```
<button aria-expanded="false" id="btn-dropdown-active-reverse" class="btn-dropdown-active-reverse__container js--btn-dropdown-trigger-active-reverse">
    <span class="btn-dropdown-active-reverse__arrow"></span>
</button>

<div aria-labelledby="btn-dropdown-active-reverse"></div>
```

You can add a circle around the dropdown icon on hover wrapping `btn-dropdown-active-reverse__container` in a `div` with a class `btn-dropdown-active-reverse__hover-circle`:


```
<div class="btn-dropdown-active-reverse__hover-circle">
    <button aria-expanded="false" id="btn-dropdown-active-reverse" class="btn-dropdown-active-reverse__container js--btn-dropdown-trigger- 
     active-reverse">
        <span class="btn-dropdown-active-reverse__arrow"></span>
    </button>
</div>
```

**Adjust color of background on hover:**

```
.btn-dropdown-active-reverse__hover-circle {
  --btn-dropdown-active-reverse-hover-circle-color: rgba(168, 168, 168, 0.2);
}
```

</details>




<details>

  <summary>btn-dropdown-in-circle-rotating</summary>



**Import SCSS:**


`@import "../../../node_modules/wp-ig-components/wp-ig-components/scss/components/buttons/btn-dropdown/btn-dropdown-in-circle-rotating";`

**Adjust:**

```
.btn-dropdown-in-circle-rotating__container {
  --btn-dropdown-in-circle-rotating-container-shadow-rgb: 0, 0, 0;
  --btn-dropdown-in-circle-rotating-container-bg-color: #508ba4;
  --btn-dropdown-in-circle-rotating-container-arrow-color: #fff;
}
```


**Import JS:**

`import { btnDropdownInCircleRotating } from "../../../node_modules/wp-ig-components/wp-ig-components/js/global/buttons/btn-dropdown/btn-dropdown-in-circle-rotating";`

You can call the function as is, without providing any arguments. But you have options: 

Arguments:

1. Boolean - if set to `true`, will close other open buttons of the same group, when you press on one. Default is `false`  

2. String - btnTriggerClass. Default set to `'js--btn-dropdown-trigger-in-circle-rotating'`, if you want to create a different group, set this value to your custom choice and change that value in your html code btn-dropdown container. Example: `div class="btn-dropdown-in-circle-rotating__container js--cardc-has-expand-toggler js--btn-dropdown-trigger--custom">....</div>` .

3. String - activation class. Default set to `btn-dropdown-in-circle-rotating--active`.

Example: 

```
btnDropdownInCircleRotating(true);
```

**HTML Code:**

```
<button aria-expanded="false" id="btn-dropdown-in-circle-rotating" class="btn-dropdown-in-circle-rotating__container js--btn-dropdown-trigger-in-circle-rotating">
    <span class="btn-dropdown-in-circle-rotating__arrow"></span>
</button>

<div aria-labelledby="btn-dropdown-in-circle-rotating"></div>
```


</details>











### Additions

<details>

  <summary>btn-dropdown-addition-circle-shadow-wrapper</summary>

**Import SCSS:**

`@import "../../../node_modules/wp-ig-components/wp-ig-components/scss/components/buttons/btn-dropdown/additions/btn-dropdown-addition-circle-shadow-wrapper";`

**Adjust:**

```
.btn-dropdown-addition-circle-shadow-wrapper {
  --btn-dropdown-addition-circle-shadow-wrapper-rgb-color: 0, 0, 0;
  --btn-dropdown-addition-circle-shadow-wrapper-bg-color: transparent;
```

**Example:**

1. Simple circle with no hover state:

```
<button aria-expanded="false" class="btn-dropdown-addition-circle-shadow-wrapper js--btn-dropdown-trigger-active-reverse">

    <div class="btn-dropdown-active-reverse__container">
        <span class="btn-dropdown-active-reverse__arrow"></span>
    </div>

</button>
```

2. Circle with hover state:

```
<button aria-expanded="false"  class="btn-dropdown-addition-circle-shadow-wrapper btn-dropdown-addition-circle-shadow-wrapper__hover  js--btn-dropdown-trigger-active-reverse">

    <div class="btn-dropdown-active-reverse__container">
        <span class="btn-dropdown-active-reverse__arrow"></span>
    </div>

</button>
```

</details>
