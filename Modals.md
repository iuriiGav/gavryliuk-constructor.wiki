<details>

  <summary>Simple modal</summary>

**HTML Code:**

```
<button class="js--modal-trigger">Open modal</button>

<div class="simple-modal__content js--modal-content" role="dialog" aria-labelledby="simple-modal__title" aria-modal="true">
  <h2 class="simple-modal__title"> Test Dialog No.1 </h2>
  <button class="btnc btnc--sm  btnc__outline  js--modal-btn-close">Close modal version 1</button>
</div>

<div class="simple-modal__overlay js--modal-overlay-container"></div>
```

`.simple-modal__title` must be included, this describes for screen readers what this modal content is for. If you don't wish to display this title, just push it off the screen with css.


**Import SCSS:**

`@import "../../../node_modules/wp-ig-components/wp-ig-components/scss/components/modals/simple-modal";`

**Import JS**

`import { simpleModal } from "../../../node_modules/wp-ig-components/wp-ig-components/js/modals/simple-modal";`

If you only have one modal on a page, you can call the `simpleModal` function without passing any arguments. If you wish to have **multiple modals on one page**, the classes `js--modal-trigger js--modal-btn-close js--modal-overlay-container js--modal-content` must be prefixed in the end with a unique identivier (e.g. `js--modal-trigger--v2 js--modal-btn-close--v2 js--modal-overlay-container--v2 js--modal-content--v2`). Then, call the function passing this prefix in the arument, e.g. `simpleModal('--v2')` Don't forget to add this prefix in HTML file.

Second argument is set to `true` by default. It prevents the body from scrolling when the modal is open and centers the modal content horuzontally. To cancel this behavior, set the second argument to `false` 


</details>