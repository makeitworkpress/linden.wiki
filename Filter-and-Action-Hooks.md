The Linden WordPress theme has some filters hooks which allow you to modify settings and templates.

## Action Hooks
In the current version, the Linden term does not use action hooks.

## Filter Hooks
Waterfall utilizes many filter hooks, which are categorized below per file

### General Filter Hooks
These are general filters described in classes/linden.php.

| Name | Passed parameters | Description | 
| ---- | ----------------- | ----------- | 
| ``'linden_configurations'`` | ``$configurations`` The array of configurations | The array with all configurations that are loaded for the Linden theme. |
| ``'linden_templates'`` | ``$templates`` The array of WordPress templates | The templates that are used for altering the template hierarchy. Helps WordPress to find the templates inside the templates folder of the theme. |
| ``'linden_modules'`` | ``$modules`` The array of theme modules | The modules that may accept a configuration, as long as these configurations are stored under a similar array key as the given module. |

### Component Class
These are filters used by the component class, located in classes\views\component.php

| Name | Passed parameters | Description | 
| ---- | ----------------- | ----------- | 
| ``'linden_{$component}_properties'`` | ``$properties`` The array of properties.  | Allows adjusting the properties that are loaded into a component. A component is a reusable part of the website, such as a grid of posts. Please replace {$component} for the actual name of the component. |

### Posts Component Class
These are filters used by the posts component, located in classes\views\components\posts.php

| Name | Passed parameters | Description | 
| ---- | ----------------- | ----------- | 
| ``'the_content'`` | ``$content`` The content within a post.  | This filter is used inside a function to retrieve the excerpt. It is also a basic filter used by WordPress. |
| ``'excerpt_length'`` | ``$lenght`` The length of an excerpt.  | This filter is used inside a function to retrieve the excerpt. It is also a basic filter used by WordPress. |
| ``'excerpt_more'`` | ``$more`` The more text used within an excerpt, defaults to ``'&hellip;'``.  | This filter is used inside a function to retrieve the excerpt. It is also a basic filter used by WordPress. |
| ``'wp_trim_excerpt'`` | ``$text`` The excerpt, ``$raw_excerpt`` The raw excerpt.  | This filter is used inside a function to retrieve the excerpt. It is also a basic filter used by WordPress. |

### Singular View Class
These are filters used by class preparing the variables for the singular template, located in classes\views\singular.php

| Name | Passed parameters | Description | 
| ---- | ----------------- | ----------- | 
| ``'the_content'`` | ``$content`` The content within a post.  | This filter is used to apply the WordPress content filters on the retrieved content outside of the loop. |

### Template View Class
These are filters used by the abstract class that is used to prepare variables for templates, located in classes\views\template.php

| Name | Passed parameters | Description | 
| ---- | ----------------- | ----------- | 
| ``'linden_template_data'`` | ``$data`` The array of data.  | The array of data that is loaded within a template, usually customizer options, meta data and general options. |
| ``'linden_($template}_properties'`` | ``$properties`` The array of properties.  | The array of prepared properties that are used in an actual templates. Please replace {$template} for the template you're referring to, for example, ``'linden_singular_template'``. |