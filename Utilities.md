Import ALL utility classes into your project:

`@import "../../../node_modules/wp-ig-components/wp-ig-components/scss/utilities/utilities-bundle";`

Or import only individual files:

1. Overflow
2. Position
3. Spacing (margin and padding)
4. Width and height

All the utility classes start with the prefix `ig-`

<details>

  <summary>Margin and padding</summary>




Padding and margin include 6 possibilities from 0 to 5. Sizes:  0, 0.25rem, 0.5rem, 1rem, 1.5rem, 3rem;

For now, there is no way to adjust the numbers.

Padding:

* `ig-p-NUMBER` - padding on all sides 
* `ig-px-NUMBER` - padding left and right
* `ig-py-NUMBER` - padding top and bottom
* `ig-pl-NUMBER` - padding left
* `ig-pr-NUMBER` - padding right
* `ig-pt-NUMBER` - padding top
* `ig-pb-NUMBER` - padding bottom

Margin: 

* `ig-m-NUMBER` - margin on all sides 
* `ig-mx-NUMBER` - margin left and right
* `ig-my-NUMBER` - margin top and bottom
* `ig-ml-NUMBER` - margin left
* `ig-mr-NUMBER` - margin right
* `ig-mt-NUMBER` - margin top
* `ig-mb-NUMBER` - margin bottom

Negative margins only exist for `margin-left` (mln), `margin-right` (mrn), `margin-top` (mtn) and `margin-bottom` (mbn)

For negative margins use the same classes just with addition of `n` after `-m-` definition, e.g. `ig-mln-1`



 
</details>