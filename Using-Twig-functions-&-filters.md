Since we're using Twig to render our templates, we can't simply add PHP to our templates to modify data or content. We'll need to resort to Twig [filters](https://twig.symfony.com/doc/2.x/filters/index.html) and [functions](https://twig.symfony.com/doc/2.x/functions/index.html).

### Using and adding custom functions

Custom Twig functions can be found in `Grrr\Twig\Functions`. New functions should usually be added there, unless they're really specific for a class (eg. a post type). An example:

```twig
{{ svg('cross')|raw }}

{#
<svg aria-hidden="true" role="presentation" focusable="false" data-icon="cross"> 
    <use xlink:href="http://localhost.example.com/app/themes/
        theme/assets/build/images/icons.svg#cross"/> 
</svg>
#}
```

### Using and adding custom filters

Custom Twig filters can be found in `Grrr\Twig\Filters`. New filters should be added there. An example:

```twig
{{ title|slugify }}

{#
i-am-the-title
#}
```

### Default functions/filters

Twig has some default filters and functions out of the box. View the [documentation](https://twig.symfony.com/doc/2.x/) to get an overview.

Timber also has some more WordPress-oriented filters and functions.  View the [documentation](https://timber.github.io/docs/) to get an overview. Note that some classes have helper classes with filters as well.

### Calling PHP functions

Note that it's possible to call native PHP functions from your Twig template by using the `function` function, but usually this is not recommended:

```twig
{{ function('php_function') }}
```