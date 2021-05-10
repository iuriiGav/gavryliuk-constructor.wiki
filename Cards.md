### Cardc
<details>

  <summary>Cardc basics</summary>
<br>
`.cardc`

`@import "../../../node_modules/wp-ig-components/wp-ig-components/scss/components/cards/cardc/cardc.scss";`

**In its basic form `cardc` is built like this:**

```
<div class="cardc">

</div>
``` 

**Start building card from elements:**

1. Add shadow to the card, use any of the existing shadow effects:

` <div class="cardc shadowc shadowc--subtle shadowc__h">...</div> `


2. Add content `<div class="cardc-content"> ... </div>

3. Fill content - possibilities: 

* `<h4>Card title</h4>` - Title
* `<p class="ig-t-muted">Subheading</p>` - Subtitle
* `<p class="cardc-content__extra-text">...</p>`- Longer text
* `<div class="cardc-content__buttons-container">...</div>` - buttons

So far our card looks like this:

```
<div class="cardc shadowc shadowc--subtle">
    <div class="cardc-content">
        <h4>Card title</h4>
        <p class="ig-t-muted">Subheading</p>
        <p class="cardc-content__extra-text">Lorem, ipsum dolor sit.</p>
        <div class="cardc-content__buttons-container">
            <a class="hov-l__b-wrap-from-corners ig-p-1"><span>Link 1</span></a>
            <a class="hov-l__b-wrap-from-corners ig-p-1"><span>Link 2</span></a>
        </div>
    </div>
</div>
```

-------------- Fill content - extra possibilities:


`cardc-content__flex` - turns content into flex container, row, justified between. This container is used to contain the icon next to the heading and subheading: 

```
<div class="cardc-content">
    <div class="cardc-content__flex">
        <div class="cardc-content__text">
            <h4>Card title</h4>
            <p class="ig-t-muted">Supporting text</p>
        </div>
        <div class="bg--circle cardc-content__icon">
            <svg xmlns="http://www.w3.org/2000/svg" height="24px" viewBox="0 0 24 24" width="24px" fill="#000000">
                <path d="M0 0h24v24H0z" fill="none" />
                <path d="M0 0h24v24H0z" fill="none" />
                <path d="M12 17.27L18.18 21l-1.64-7.03L22 9.24l-7.19-.61L12 2 9.19 8.63 2 9.24l5.46 4.73L5.82 21z" />
            </svg>
        </div>
    </div>
</div>

```

`cardc-content__flex--reverse` - swap icon and heading places (left and right)


-------------- Content also can be places in header:

`cardc-content cardc-content--header`

```
<header class="cardc-content cardc-content--header">
    <h4>Card title</h4>
    <p class="ig-t-muted">Supporting text</p>
</header>
```

You can also use icon in the header and reverse direction using the same classes:

```
<header class="cardc-content cardc-content--header">
    <div class="cardc-content__flex cardc-content__flex--reverse">
        <div>
            <h4>Card title</h4>
            <p class="ig-t-muted">Supporting text</p>
        </div>
        <i class="bg--circle cardc-header__icon">
            <svg xmlns="http://www.w3.org/2000/svg" height="24px" viewBox="0 0 24 24" width="24px" fill="#000000">
                <path d="M0 0h24v24H0z" fill="none" />
                <path d="M17 12h-5v5h5v-5zM16 1v2H8V1H6v2H5c-1.11 0-1.99.9-1.99 2L3 19c0 1.1.89 2 2 2h14c1.1 0 2-.9 2-2V5c0-1.1-.9-2-2-2h- 
                 1V1h-2zm3 18H5V8h14v11z" />
            </svg>
        </i>
    </div>
</header>
```




4. Add image:

-------------- As a normal image:

```
<div class="cardc">
    <img src="..." alt="">
    <div class="cardc-content">
        <h4>Card title</h4>
        <p class="">Supporting text</p>
    </div>
</div>
```

-------------- As a background image for better centering and responsivness:

_Mace sure to add `cardc__img` to div containing bg-image._

```
<div class="cardc shadowc shadowc--subtle shadowc__h">
    <div class="cardc__img" style="background-image: url(...);"></div>
    <div class="cardc-content">
        <h4>Card title</h4>
        <p class="ig-t-muted">Supporting text</p>
    </div>
</div>
```

5. Adjust styles:

```
.cardc {
  --cardc-background-color: #fff;
  --cardc-width: 290px;
  --cardc-margin: 0.2rem 1rem;
  --cardc-content-padding: 1em;
  --cardc-header-padding: 0.4em 1em;
  --cardc-image-min-height: 300px;
  --cardc-image-max-height: 300px;
  --cardc-content-extra-text-mt: 1.2rem;
  --cardc-content-extra-text-opacity: .78;
  --cardc-content-btn-container-mt: 1.2rem;
  --flex-area-with-icon-reverse-icon-mr: 1.4em;
}
```


***
</details>




### Address Card
<details>

  <summary>Instructions</summary>
<br>

**HTML Code:**

```
<address>
    <ul class="ig-contact-box__container">
        <li class="ig-contact-box__email-list-item">
            <a class="ig-contact-box__email-link" href="mailto:info@myemail.co">info@myemail.co</a>
        </li>
    <br>
        <li class="ig-contact-box__phone-list-item">
            <a class="ig-contact-box__phone-link" href="tel:29123123">
            29123123
            </a>
        </li>
    <br>

        <li class="ig-contact-box__address-list-item">
            <p>Some stree name 123</p>
            <p> MyStreetName 24 </p>
            <p>LV-1111</p>
            <p>Riga, Latvia</p>
        </li>
    </ul>
</address>
```

**Import SCSS file:** 

[contact-box.scss](https://github.com/iuriiGav/gavryliuk-constructor/blob/master/wp-ig-components/scss/components/cards/contact-box/contact-box.scss)

`@import './path/to/file/../node_modules/wp-ig-components/scss/components/cards/contact-box/contact-box';`




</details>