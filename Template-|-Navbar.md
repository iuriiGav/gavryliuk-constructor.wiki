<details>

  <summary>Main (heading) navbar. HTML Structure and JS code</summary> <br>


```
<header class="js--nav-container">

    <nav class="dma-is-main-nav__wrapper js--nav dma__hide-on-bp">

        <a href="#" class="dma-is-main-nav__logo hov-l__bb-up">
            Kristaps Petersons
        </a>

        <div class="btn-hamburger__wrapper">
            <button class="btn-hamburger__general js--btn-hamburger-general js--nav-trigger" aria-label=”Open-the-menu” aria-expanded="false">
                <span></span>
                <span></span>
                <span></span>
            </button>
        </div>

        <ul class="dma__container js--nav-list js--css--nav-hover-off">
            <li class="dma__list-item js--nav-item">
                <a href="#" class="dma__label js--nav-link hov-l__bb-up">
                    Compositions
                </a>
            </li>
            <li class="dma__list-item js--nav-item">
                <a href="#" class="dma__label js--nav-link hov-l__bb-up">
                    Audio & Video
                </a>
            </li>
            <li class="dma__list-item js--nav-item">
                <a href="#" class="dma__label js--nav-link hov-l__bb-up">
                    Events & News
                </a>
            </li>

            <li class="dma__list-item js--nav-item js--nav-item-has-dropdown">
                <a href="#" class="dma__label js--nav-link hov-l__bb-up js--btn-dropdown-trigger-active-reverse" aria-expanded="false" aria-controls="dropdown-menu-3-3" id="dropdown-menu-3-3-btn">
                    Media
                    <span class="btn-dropdown-active-reverse__container"> <span class="btn-dropdown-active-reverse__arrow"></span> </span>
                </a>
                <ul aria-labelledby="dropdown-menu-3-3-btn" class="dma__hiddent-content dma__hiddent-content--animated dma-animation__translate-z js--dropdown-list">
                    <li class="dma__list-item js--nav-item"><a href="#" class="hov-l__bb-up">Recordings </a></li>
                    <li class="dma__list-item js--nav-item"><a href="#" class="hov-l__bb-up">Press</a></li>
                    <li class="dma__list-item js--nav-item"><a href="#" class="hov-l__bb-up">Press</a></li>
                    <li class="dma__list-item js--nav-item"><a href="#" class="hov-l__bb-up">Press</a></li>
                </ul>
            </li>

            <li class="dma__list-item js--nav-item">
                <a href="#" class="dma__label js--nav-link hov-l__bb-up">
                    Contact
                </a>
            </li>

        </ul>

    </nav>
</header>
```

**HTML Code breakdown:**

1. `<header class="js--nav-container"></header>` Can be any other html tag like div, section etc. Class name is optional. This class name is passed to JS function as the first argument to localize the scope of the function effect only to this menu. Function can be called multiple times if necessary to activate other menus just by passing a corresponding class name of the wrapper as the first argument.

2. `<nav class="js--nav"></nav>`

A navigation menu `<nav></nav>` must have this exact class name `js--nav`.

3. `<button class="js--nav-trigger" aria-label=”Open-the-menu” aria-expanded="false">`

A button that opens a navbar when it is collapsed must have this exact class `js--nav-trigger`

**!!Important!!** If the button contains children elements (spans, icons, before, after etc) add this snippet to the button container

```
.your-button-container-class > * {
  pointer-events: none;
}
```

This will prevent from event.target target the children element and would only target the trigger. 

Clicking on the `js--nav-trigger` will add class `js--css--nav-is-open` to the `<nav class="js--nav">`. Use `js--css--nav-is-open` for styling the expandable element. 


4. `<ul class="js--nav-list"></ul>`

Must contain this exact class name `js--nav-list`

5. `<li class="js--nav-item"></li>`

Must contain this exact class name `js--nav-item`

6. `<li class="js--nav-item js--nav-item-has-dropdown"></li>`

If list item holds a `<ul>` or `<ol>`, it must have a class `js--nav-item-has-dropdown` to indicate to JS that there is a dropdown menu to be worked with,

Clicking on `js--nav-item` that has class `js--nav-item-has-dropdown` toggles class `js--css--dropdown-is-open` whick is responsible for showing and hiding the dropdown content. Style your css according to this class.

7. `<a href="#" class="js--nav-link"></a>` 

Must contain this exact class name `js--nav-link`.

Import JS function:

``



Arguments:

1. `localizationWrapper` - string. **REQUIRED**. 

2. `dropdownIconActiveClass` - string. Optional. **Default `''`**. If there is no dropdown menu indication icon, you can leave this as an empty sting. Otherwise add a class that changes the state of your dropdown indication icon on click. 

3. `mainNavTriggerActiveClass` -  string. Optional. **Default `''`**. If you don't plan to change the look of your hamburger (or other) button on nav opening, you can leave as an empty string. Otherwise add class name that is responsible for the animation of the navbar trigger button. This is added to the element with class `js--nav-trigger`. So the css must be styled accordingly.  

4. `startFocusTrappingOnBreakpoint` - integer. Optional, **Default `false`** If your nav menu is collapsed on the biggest screen, meaning it requires a button press to display a full nav, leave this as false. Otherwise, provide here a breakpoint at which the navbar is collapsing into the button so the focus will start being trapped when the navbar is expanded on the button click. Otherwise, the focus will be only trapped in the navbar and it would be impossible to explore the page with keyboard only.

5. `incrementZIndex` - boolean. Optional. **Default `false`**. Some link hover effects are styled with :after and :before pseudo classes in css. To come through, they need z-index hierarchy. If there is a problem with css hover effects on `js--nav-link` try setting this to `true`.




</details>