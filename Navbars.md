###  Simple Navbar Sliding From Top To Bottom. Outline on hover
<details>

  <summary>Instructions</summary>

<br>
Current navbars available:

    $navbar_name = 'snttbc';
    $navbar_name = 'snttb';


**Impport appropriate SCSS file:**


[snttb.scss](https://github.com/iuriiGav/gavryliuk-constructor/blob/master/wp-ig-components/scss/components/navbars/nav-v1-snttb/snttb.scss)

`@import './path/to/file/../node_modules/wp-ig-components/scss/components/navbars/nav-v1-snttb/snttb'`

[snttbc.scss](https://github.com/iuriiGav/gavryliuk-constructor/blob/master/wp-ig-components/scss/components/navbars/nav-v1-snttb/snttbc.scss)

`@import './path/to/file/../node_modules/wp-ig-components/scss/components/navbars/nav-v1-snttb/snttbc'`

**Copy and paste customization file to your project:**

[snttb-custom.scss](https://github.com/iuriiGav/gavryliuk-constructor/blob/master/wp-ig-components/scss/components/navbars/nav-v1-snttb/custom/snttb-custom.scss)

[snttbc-custom.scss](https://github.com/iuriiGav/gavryliuk-constructor/blob/master/wp-ig-components/scss/components/navbars/nav-v1-snttb/custom/snttbc-custom.scss)


**Copy php template file to your template-parts:**

[snttb-all.php](https://github.com/iuriiGav/gavryliuk-constructor/blob/master/wp-ig-components/php/navbars/templates/nav-v1-snttb/snttb-all.php)
 
Set the `$navbar_name` to the desired navbar, corresponding with the scss file name.


**Copy walker class to your inc:**

[navbar-dropdown-walker.php](https://github.com/iuriiGav/gavryliuk-constructor/blob/master/wp-ig-components/php/navbars/walkers/navbar-dropdown-walker.php)

Set the `$navbar_name` to the desired navbar, corresponding with the scss file name.


**Require walker in your functions.php:**

`require_once get_template_directory() . '/inc/walkers/nav-v1-snttb/snttb-walker-all.php';`


**Import JS files:**

`import { registerSNTTBNavbarFunctions } from './path/to/file/../node_modules/wp-ig-components/js/navbars/nav-v1-snttb/snttb-all'`


`registerSNTTBNavbarFunctions` arguments: 


`navName`             - your chosen navbar name


`dropdownOnClickOnly` - true or false, 
                        if chosen true, dropdown opens only
                        on click, not hover


`breakpoint`          - specify the main breakpoint of the navbar (corresponding to  $navbar-breakpoint-main variable in base.scss)

Example: `registerSNTTBNavbarFunctions('snttb', true, 767)`


</details>

### Simple Full Screen Navbar Sliding From Two Sides. Underline on hover

<details>

 <summary>Instructions</summary>

Current navbars awailable:

    $navbar_name = 'ofts';
    $navbar_name = 'oftsc';

**Impport appropriate SCSS file:**

[ofts.scss](https://github.com/iuriiGav/gavryliuk-constructor/blob/master/wp-ig-components/scss/components/navbars/nav-v2-ofts/ofts.scss)

`@import './path/to/file/../node_modules/wp-ig-components/scss/components/navbars/nav-v2-ofts/ofts'`

[oftsc.scss](https://github.com/iuriiGav/gavryliuk-constructor/blob/master/wp-ig-components/scss/components/navbars/nav-v2-ofts/oftsc.scss)

`@import './path/to/file/../node_modules/wp-ig-components/scss/components/navbars/nav-v2-ofts/oftsc'`

**Copy and paste your customization file:**

[ofts-custom.scss](https://github.com/iuriiGav/gavryliuk-constructor/blob/master/wp-ig-components/scss/components/navbars/nav-v2-ofts/custom/ofts-custom.scss)

[oftsc-custom.scss](https://github.com/iuriiGav/gavryliuk-constructor/blob/master/wp-ig-components/scss/components/navbars/nav-v2-ofts/custom/oftsc-custom.scss)


**Copy php template file to your template-parts:**

[ofts-all.php](https://github.com/iuriiGav/gavryliuk-constructor/blob/master/wp-ig-components/php/navbars/templates/nav-v2-ofts/ofts-all.php)


Set the `$navbar_name` to the desired navbar, corresponding with the scss file name:

`1. $navbar_name = 'ofts';`

`2. $navbar_name = 'oftsc';`


Set the `$overlay_option` to your desired overlay:

  ` 1. 'sliding-from-top-to-bottom'`

   `2. 'sliding-from-two-sides'`


**Copy walker class to your inc:**

[navbar-dropdown-walker.php](https://github.com/iuriiGav/gavryliuk-constructor/blob/master/wp-ig-components/php/navbars/walkers/navbar-dropdown-walker.php)

Set the `$navbar_name` to the desired navbar, corresponding with the scss file name.


**Require walker in your functions.php:**

`require_once get_template_directory() . '/inc/walkers/nav-v1-snttb/snttb-walker-all.php';`

**Import JS files:**

`import { registerSNTTBNavbarFunctions } from './path/to/file/../node_modules/wp-ig-components/js/navbars/nav-v1-ofts/ofts-all'`

`registerSNTTBNavbarFunctions` arguments: 


`navName` -     your chosen navbar name
`breakpoint` -  specify the main breakpoint of the navbar (corresponding to  $navbar-breakpoint-main variable in base.scss)
`overlayName` - Chose the overlay you desire. Options:
   1. `'sliding-from-top-to-bottom'`
   2. `'sliding-from-two-sides'`

Example: `registerSNTTBNavbarFunctions('ofts', 767, 'sliding-from-two-sides')`

</details>

### Full Screen Pushing Navigation

<details>

 <summary>Instructions</summary>

Current navbars awailable:

   1. `$navbar_name = 'fspn'`;
   2. `$navbar_name = 'fspnc'`;

**Impport appropriate SCSS file:**

[fspn.scss](https://github.com/iuriiGav/gavryliuk-constructor/blob/master/wp-ig-components/scss/components/navbars/nav-v3-fspn/fspn.scss)

[fspnc.scss](https://github.com/iuriiGav/gavryliuk-constructor/blob/master/wp-ig-components/scss/components/navbars/nav-v3-fspn/fspnc.scss)

**Copy and paste your customization file:**

[fspn-custom.scss](https://github.com/iuriiGav/gavryliuk-constructor/blob/master/wp-ig-components/scss/components/navbars/nav-v3-fspn/custom/fspn-custom.scss)

[fspnc-custom.scss](https://github.com/iuriiGav/gavryliuk-constructor/blob/master/wp-ig-components/scss/components/navbars/nav-v3-fspn/custom/fspnc-custom.scss)

**Copy php template file to your template-parts:**

[fspn-all.php](https://github.com/iuriiGav/gavryliuk-constructor/blob/master/wp-ig-components/php/navbars/templates/nav-v3-fspn/fspn-all.php)

Set the `$navbar_name` to the desired navbar, corresponding with the scss file name.
   1. `$navbar_name = 'fspn'`;

   2. `$navbar_name = 'fspnc'`;

Set the `$reverse` to your desired value:

   1. `false`   - navbar slides from the left

   2. `true`    - navbar slides from the right

**Copy walker class to your inc:**

[navbar-dropdown-walker.php](https://github.com/iuriiGav/gavryliuk-constructor/blob/master/wp-ig-components/php/navbars/walkers/navbar-dropdown-walker.php)

Set the `$navbar_name` to the desired navbar, corresponding with the scss file name.


**Require walker in your functions.php:**

`require_once get_template_directory() . '/inc/walkers/nav-v1-snttb/snttb-walker-all.php';`

**Import JS files:**

`import { animateHamburgerBtnArrowAndRing } from './path/to/file/../node_modules/wp-ig-components/js/global/buttons/btn-hamburger__arrow-and-ring.js'`

`animateHamburgerBtnArrowAndRing` arguments: 

`openNav` - default is false, you can set to the class name which is responsible for openning you nav (in this nav `'ig-fspn-nav-is-open'`, 
            `'ig-fspnc-nav-is-open'`)

</details>
