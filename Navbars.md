# Simple Navbar Sliding From Top To Bottom. Outline on hover
<details>

  <summary>Use Instructions</summary>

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