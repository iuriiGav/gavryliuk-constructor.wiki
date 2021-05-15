<details>

  <summary>Heading and subheading</summary><br>

```
<div class="cardc-content">
    <h4 class="ig-t-left">Card title</h4>
    <p class="ig-t-muted">Subheading</p>
</div>
```

* `ig-t-left` positions text left
* `ig-t-muted` mute the text for clear hierarchy 

Replace with your own classes for customization

<details>



  <summary>Full Card Example</summary><br>

```
<div class="cardc shadowc shadowc--subtle shadowc__h">
    <div class="cardc-content">
        <h4 class="ig-t-left">Card title</h4>
        <p class="ig-t-muted">Subheading</p>
    </div>
</div>
```

</details>

***

</details>


<details>
<summary>Extra text content</summary><br>

`.cardc-content__extra-text`


```
<p class="cardc-content__extra-text">
     Lorem, ipsum dolor sit amet consectetur adipisicing elit. 
     Ex veritatis dolores eligendi hic 
     repellat modi vel aliquam velit animi deserunt.
</p>

```

***

</details>








<details>

  <summary>Icon</summary><br>

```
<i class="cardc-content__icon hov-i__bg-circle">
    <svg xmlns="http://www.w3.org/2000/svg" height="24px" viewBox="0 0 24 24" width="24px" fill="#000000">
        <path d="M0 0h24v24H0z" fill="none" />
        <path d="M12 8c1.1 0 2-.9 2-2s-.9-2-2-2-2 .9-2 2 .9 2 2 2zm0 2c-1.1 0-2 .9-2 2s.9 2 2 2 2-.9 2-2-.9-2-2-2zm0 6c-1.1 0-2 .9-2 2s.9 2 2 2 2-.9 2-2-.9-2-2-2z" />
    </svg>
</i>
```

`hov-i__bg-circle` adds a round background on hover. _!!! Note, import icon hover classes for this to work_ 

* `hov-i__bg-circle` has modifiers `hov-i__bg-circle--sm` and `hov-i__bg-circle--light`

To space icon and other content use class `cardc-content__flex` and the following structure:

```
<div class="cardc shadowc shadowc--subtle shadowc__h">
    <div class="cardc-content">
        <div class="cardc-content__flex">
            <div class="cardc-content__text">
                <h4>Card title</h4>
                <p class="ig-t-muted">Supporting text</p>
            </div>
            <i class="cardc-content__icon hov-i__bg-circle">
                <svg xmlns="http://www.w3.org/2000/svg" height="24px" viewBox="0 0 24 24" width="24px" fill="#000000">
                    <path d="M0 0h24v24H0z" fill="none" />
                    <path d="M12 8c1.1 0 2-.9 2-2s-.9-2-2-2-2 .9-2 2 .9 2 2 2zm0 2c-1.1 0-2 .9-2 2s.9 2 2 2 2-.9 2-2-.9-2-2-2zm0 6c-1.1 0-2 
                     .9-2 2s.9 2 2 2 2-.9 2-2-.9-2-2-2z" />
                </svg>
            </i>
        </div>
    </div>
</div>
```

***

</details>

<details>

  <summary>Icons Multiple</summary><br>

```
<div class="cardc shadowc shadowc--subtle">
    <div class="cardc-content">
        <div class="cardc-content__buttons-container cardc-content__buttons-container--space-between">
            <div class="cardc-buttons__links">
                <a class="hov-l__b-wrap-from-corners ig-p-1"><span>Link 1</span></a>
                <a class="hov-l__b-wrap-from-corners ig-p-1"><span>Link 2</span></a>
            </div>
            <div class="cardc-buttons__icons-container">
                <i class="cardc-buttons__icon hov-i__bg-circle hov-i__bg-circle--sm  ">
                    <svg xmlns="http://www.w3.org/2000/svg" height="24px" viewBox="0 0 24 24" width="24px" fill="#000000">
                        <path d="M0 0h24v24H0z" fill="none" />
                        <path d="M12 21.35l-1.45-1.32C5.4 15.36 2 12.28 2 8.5 2 5.42 4.42 3 7.5 3c1.74 0 3.41.81 4.5 2.09C13.09 3.81 14.76 3 
                          16.5 3 19.58 3 22 5.42 22 8.5c0 3.78-3.4 6.86-8.55 11.54L12 21.35z" />
                    </svg>
                </i>

                <i class="cardc-buttons__icon hov-i__bg-circle hov-i__bg-circle--sm">
                    <svg xmlns="http://www.w3.org/2000/svg" height="24px" viewBox="0 0 24 24" width="24px" fill="#000000">
                        <path d="M0 0h24v24H0z" fill="none" />
                        <path d="M12 8c1.1 0 2-.9 2-2s-.9-2-2-2-2 .9-2 2 .9 2 2 2zm0 2c-1.1 0-2 .9-2 2s.9 2 2 2 2-.9 2-2-.9-2-2-2zm0 6c-1.1 
                          0-2 .9-2 2s.9 2 2 2 2-.9 2-2-.9-2-2-2z" />
                    </svg>
                </i>
            </div>
        </div>
    </div>
</div>
```

</details>

<details>

  <summary>Links / buttons</summary><br>

```
<div class="cardc-content__buttons-container">
    <a class="hov-l__b-wrap-from-corners ig-p-1"><span>Link 1</span></a>
    <a class="hov-l__b-wrap-from-corners ig-p-1"><span>Link 2</span></a>
</div>
```

Card links must be wrapped in `cardc-content__buttons-container` class

* To style links add your custom styles or use utility classes.

<details>

  <summary>Example:</summary><br>

```
<div class="cardc shadowc shadowc--subtle">
    <div class="cardc-content">
        <div class="cardc-content__buttons-container">
            <a class="hov-l__b-wrap-from-corners ig-p-1"><span>Link 1</span></a>
            <a class="hov-l__b-wrap-from-corners ig-p-1"><span>Link 2</span></a>
        </div>
    </div>
</div>
```

***

</details>

 
</details>





<details>

  <summary>Image / image</summary><br>

```
<div class="cardc shadowc shadowc__h shadowc--subtle">
    <img src="<?php echo get_template_directory_uri() . '/assets/images/randoms/horizontal/rand-class-1.jpg' ?>" alt="">
</div>
```

***

</details>

<details>

  <summary>Image / background-image</summary><br>

`cardc__img`

```
<div class="cardc shadowc shadowc__h shadowc--subtle">
    <div class="cardc__img" style="background-image: url(...);"> </div>
</div>
```

***

</details>


<details>
  <summary>Image / background-image with inner content HEADING AND SUBHEADING ONLY</summary><br>

`.cardc__img` `.cardc-img__content-container`

```
<div class="cardc__img cardc-img__content-container" style="background-image: url(...);">
    <div class="cardc-img__text cardc-img__text--light">
        <h3>Card title</h3>
        <p>Supporting text</p>
    </div>
</div>
```

***

</details>

<details>
  <summary>Image / background-image with inner content HEADING AND ICONS</summary><br>

* Add a modifier class `cardc-img__content-container--c-between` to space icons div and header div between horizontally. 
* Use helper classes to style icons depending on the lightness of the background image:

`i-svg-light`

`hov-i__bg-circle--light` 

`hov-i__bg-circle--sm` 

<details>
  <summary>Example:</summary><br>

```
<div class="cardc__img cardc-img__content-container cardc-img__content-container--c-between" style="background-image: url(<?php echo get_template_directory_uri() . '/assets/images/randoms/vertical/v-rand-2.jpg' ?>);">
    <div class="cardc-buttons__icons-container">
        <i class="i-svg-light  cardc-buttons__icon hov-i__bg-circle hov-i__bg-circle--light hov-i__bg-circle--sm  ">

            <svg xmlns="http://www.w3.org/2000/svg" height="24px" viewBox="0 0 24 24" width="24px" fill="#000000">
                <path d="M0 0h24v24H0z" fill="none" />
                <path d="M12 21.35l-1.45-1.32C5.4 15.36 2 12.28 2 8.5 2 5.42 4.42 3 7.5 3c1.74 0 3.41.81 4.5 2.09C13.09 3.81 14.76 3 16.5 3 
                  19.58 3 22 5.42 22 8.5c0 3.78-3.4 6.86-8.55 11.54L12 21.35z" />
            </svg>
        </i>
        <i class="i-svg-light  cardc-buttons__icon hov-i__bg-circle hov-i__bg-circle--light hov-i__bg-circle--sm">
            <svg xmlns="http://www.w3.org/2000/svg" height="24px" viewBox="0 0 24 24" width="24px" fill="#000000">
                <path d="M0 0h24v24H0z" fill="none" />
                <path d="M12 8c1.1 0 2-.9 2-2s-.9-2-2-2-2 .9-2 2 .9 2 2 2zm0 2c-1.1 0-2 .9-2 2s.9 2 2 2 2-.9 2-2-.9-2-2-2zm0 6c-1.1 0-2 .9-2 
                  2s.9 2 2 2 2-.9 2-2-.9-2-2-2z" />
            </svg>
        </i>
    </div>
    <div class="cardc-img__text cardc-img__text--light">
        <h3>Card title</h3>
        <p>Supporting text</p>
    </div>
</div>
```
</details>

</details>

<details>
  <summary>Text background for greater readability</summary><br>

`cardc__text-background`

`<div class="cardc__text-background"></div>`

**Adjust:**

```
.cardc__text-background {
  --cardc-text-background-color: rgba(0,0,0, 0.2);
  --cardc-text-background-height: 40%;
}
```

Don't wrap anything in this div, just put it as a stand alone element. 

<details>
  <summary>Example:</summary><br>

```
<div class="cardc shadowc shadowc__h shadowc--subtle">
    <div class="cardc__img cardc-img__content-container" style="background-image: url(<?php echo get_template_directory_uri() . '/assets/images/randoms/vertical/v-rand-5.jpg' ?>);">
    <div class="cardc__text-background"></div>
        <div class="cardc-img__text cardc-img__text--light">
            <h3>Card title</h3>
            <p>Supporting text</p>
        </div>
    </div>
</div>
```

</details>

</details>


















<details>
  <summary>Expandable Content</summary><br>

`cardc-expandable-content`


1. Inside `cardc-content` div add div with a class `cardc-expandable-content`. This div will be a container for the content you wish to be expandable. 

2. Add class `js--cardc-has-expand` to div with a class `cardc-content`. 

3. Add class `js--cardc-has-expand-toggler` to the element which is responsible for triggering expandable content opening, e.g. btn-dropdown.

**Import JS:**

`import { cardcToggleExpand } from "../../../node_modules/wp-ig-components/wp-ig-components/js/cardc/expand-content/cardc-toggle-expand";`

You can call this function without passing any arguments. But you have options:

**Arguments:**

1. Boolean - default false. If set to true, all the expandable content elements that share the same toggler class, e.g. default `js--cardc-has-expand-toggler`, will be closed when the next one is open. 

2. String - default false. If first argument set to true, here add a class which is responsible for dropdown toggler change when pressed, e.g. `btn-dropdown-in-circle-rotating--active`.

3.. String- default `'js--cardc-has-expand-toggler'` - toggler class name. You can add custom class to HTML in order to make a group of dropdown elements, that can be controlled with the first argument. For example add `js--my-custom-toggler` class to your btn-dropdown and then call a function `cardcToggleExpand(true, 'js--my-custom-toggler')`;


**Adjust CSS of expandable content:**

```
.cardc-expandable-content {
  --cardc-expandable-content-transition: all 0.4s;
  --cardc-expandable-content-open-max-height: 500px;
}
```


<details>
  <summary>Example:</summary><br>

```
<div class="cardc shadowc shadowc--subtle">
    <div class="cardc-content js--cardc-has-expand">
        <div class="cardc-content__buttons-container cardc-content__buttons-container--space-between">
            <div class="cardc-buttons__links">
                <a class="hov-l__b-wrap-from-corners ig-p-1"><span>Link 1</span></a>
                <a class="hov-l__b-wrap-from-corners ig-p-1"><span>Link 2</span></a>
            </div>
            <div class="cardc-buttons__icons-container">
                <div class="btn-dropdown-in-circle-rotating__container js--cardc-has-expand-toggler" data-js-trigger="btn-dropdown-in- 
                            circle-rotating">
                    <span class="btn-dropdown-in-circle-rotating__arrow"></span>
                </div>
            </div>
        </div>
        <div class="cardc-expandable-content">
            <p class="cardc-content__extra-text">
                Lorem ipsum dolor sit amet, consectetur adipisicing elit. Laboriosam, aliquam.
            </p>
        </div>
    </div>
</div>
```

</details>

</details>