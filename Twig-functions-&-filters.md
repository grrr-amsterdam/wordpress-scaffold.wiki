Since we're using Twig to render our templates, we can't simply add PHP to our templates to modify data or content. We'll need to resort to Twig filters and functions.

## Using and adding custom functions

Custom Twig functions can be found in `Grrr\Twig\Functions`. New functions should usually be added there, unless they're really specific for a class (eg. a post type).

Example: a function function to get an icon from a generated SVG icon sprit:

```twig
{{ svg('cross')|raw }}
```

.... which will output:

```
<svg aria-hidden="true" role="presentation" focusable="false" data-icon="cross"> 
    <use xlink:href="http://localhost.example.com/app/themes/<theme>/assets/build/images/icons.svg#cross"/> 
</svg>
```

## Using and adding custom filters

Custom Twig functions can be found in `Grrr\Twig\Filters`. New filters should be added there.

Example: a simple slugify filer:

```twig
{{ title|slugify }}
```

.... which will output:

```
i-am-the-title
```

## Default functions/filters

### Twig defaults

Twig has some default filters and functions out of the box. View the [documentation](https://twig.symfony.com/doc/2.x/) to get an overview.

### Timber defaults

See the [Timber documentation](https://timber.github.io/docs/guides/filters/) for all available filters. Note that some classes have helper classes with functions as well.

Note that it's possible to call native PHP functions from your Twig template by using the `function` function, but usually this is not recommended:

```twig
{{ function('php_function') }}
```