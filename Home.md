# Welcome to the Preview Menu wiki!
Last updated for version 0.1.1

## Documentation

You can use these filters inside your theme functions.php file or in a plugin.

*   [`preview_menu_capability`](#filter-preview_menu_capability)
*   [`preview_menu_default_location`](#filter-preview_menu_default_location)
*   [`preview_menu_enable_meta_box`](#filter-preview_menu_enable_meta_box)

***

### Filter: `preview_menu_capability`
Change the capability required to access this plugin.  
**Since:**  0.1.1  
**Default:** `edit_theme_options`  
```
@since  0.1.1

@param  string
@return string  A valid capability.
```

***

### Filter: `preview_menu_default_location`
Allow filter for subtitle classes to overwrite, remove or add classes.  
**Since:**  0.1  
**Default:** `primary`
```
@since  0.1

@param  string
@return string  An existing menu location.
```

***

### Filter: `preview_menu_enable_meta_box`
Show/Hide the meta box  
**Since: 0.1**  
**Default:** `true`  
```
@since   0.1

@param   bool
@return  bool
```

***