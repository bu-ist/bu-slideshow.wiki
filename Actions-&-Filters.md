## Actions
### bu_slideshow_enqueued 
_Available in upcoming release: v2.2.1_

Action fires after slideshow is fully enqueued, before rendering. 
   

## Filters
### bu_slideshow_caption_positions
Allows modification of available positions. Passes array of current options. 
```php
// default
$caption_positions = array(
    'Top Right' => 'caption-top-right', 
    'Top Center' => 'caption-top-center', 
    'Top Left' => 'caption-top-left', 
    'Middle Center' => 'caption-center-center', 
    'Bottom Right' => 'caption-bottom-right', 
    'Bottom Center' => 'caption-bottom-center', 
    'Bottom Left' => 'caption-bottom-left'
);
```  
---
### bu_slideshow_supported_post_types
Controls visibility of the "Add Slideshow" button on the post edit screen. Passes array of supported post types.
```php
// default
$supported_post_types = array('page', 'post');
```
---
### bu_slideshow_insert_slideshow_screens
Allows the "Add Slideshow" button to be placed on other editor screens. Passes an array of `screen_id` values, as pulled from `$current_screen->id`.
```php
// default
$editor_screens = array();
```