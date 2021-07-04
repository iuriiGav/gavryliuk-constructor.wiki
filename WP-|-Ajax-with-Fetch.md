<details>

  <summary>STEP 1: functions.php</summary>

Localize script:

```
<?php
function ig_localize_js_script()
{
    wp_enqueue_script('ajax', get_template_directory_uri() . '/src/js/ajax/ajax-scripts.js', array('jquery'), '1.0.0', true);

    wp_localize_script(
        'ajax',
        'wpAjax',
        array('ajaxUrl' => admin_url('admin-ajax.php'))
    );
}


add_action('wp_enqueue_scripts', 'ig_localize_js_script');
```

In this script parameters `ajax`, `wpAjax`, `ajaxURL` can have any random names.

enqueued script must be a javascript file that will hold all of the ajax(fetch) functions.

</details>

<details>

  <summary>STEP 2: your-php.php</summary>

```
<?php

add_action('wp_ajax_nopriv_some_action_name', 'your_function_with_data');
add_action('wp_ajax_some_action_name', 'your_function_with_data');

function your_function_with_data() {

$received_data = $_POST['some-data'];

?>


<h1><?php echo $received_data?></h1>

<?php


    die();
}
```

```
add_action('wp_ajax_nopriv_some_action_name', 'your_function_with_data');
add_action('wp_ajax_some_action_name', 'your_function_with_data');
```

These two actions are required. Hooks `wp_ajax_nopriv_{some_action_name}` and `wp_ajax_{some_action_name}` - `some_action_name` can be any value at all, later specified in js fetch method as an action. _see step 3_

`$received_data = $_POST['some-data']` - this way you receive a data from the javascript file that has been appended to data body (`formData` in this example in step 3)

`<h1><?php echo $received_data?></h1>` - html code will be returned with response from php to javascript if you use in js file `res.text()`


</details>


<details>

  <summary>STEP 3: ajax-scripts.js</summary>

```
    yourAjaxTrigger.addEventListener("click", function (e) {
      e.preventDefault();
          
      const formData = new FormData();

      formData.append("action", "some_action_name");
      formData.append("some-data", 'some-data-here);

      fetch(wpAjax.ajaxUrl, {
        method: "POST",
        credentials: "same-origin",
        body: formData,
      })
        .then((res) => {
                    return res.text();
        })
        .then((data) => {
                    document.getElementsByClassName("posts-page__sorting-container")[0].innerHTML = data;
        })
        .catch((err) => console.log(err, "err"));
    });
```

`const formData = new FormData();` - required. This will organize the body of your fetch request.
`formData.append("action", "filter_events_news")` - required. Must have the same name as `some_action_name` in `wp_ajax_nopriv_{some_action_name}` and `wp_ajax_{some_action_name}` hooks. 

`fetch(wpAjax.ajaxUrl, {...` - address must be the same as the values provided in `wp_localize_script` in step 1.


</details>