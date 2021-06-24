
<details>

  <summary>Images</summary><br>

**Print image by ID:**

```
function echoImageByID($imgID, $imgSize, $textDomain, $classes)
{
    echo '<img ' . 'class="' . $classes . '"' . 'src="' . esc_url(wp_get_attachment_image_src($imgID, $imgSize)[0]) . '"' . 'alt="' . esc_html__(get_post_meta($imgID, '_wp_attachment_image_alt', TRUE), $textDomain) . '">';
}
```

Example:  `echoImageByID(get_field('ig_frontpage_hero_image'), 'full', 'kp', 'test');`


**Get Image URL by ID:**
```
function getImgURLByID($imgID, $imgSize) {
    esc_url(wp_get_attachment_image_src($imgID, $imgSize)[0]);
}
```
</details>


<details>

  <summary>Get Global Texts</summary><br>

```
<?php
function ig_get_page_ID_by_template_name($template_name)
{
  $args = [
    'post_type' => 'page',
    'fields' => 'ids',
    'nopaging' => true,
    'meta_key' => '_wp_page_template',
    'meta_value' => $template_name . '.php',
  ];
  return get_posts($args);
}
```




```
<?php
function ig_get_global_text($field)
// enter a string only into the $field arameter without get_field()
{
    $btns_page_ID = ig_get_page_ID_by_template_name('page-templates/page-global-texts');
      return esc_html__(get_field($field, $btns_page_ID[0]), 'text-domain');
}
function ig_get_global_text_wysiwyg($field)
// enter a string only into the $field arameter without get_field()
{
    $btns_page_ID = ig_get_page_ID_by_template_name('page-templates/page-global-texts');
    return wp_kses_post(wpautop(get_field($field, $btns_page_ID[0]), 'text-domain'));
}
```
</details>