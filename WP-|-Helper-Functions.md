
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

