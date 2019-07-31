Each Twig template can access a global _context_, given that it's not included with the `only` attribute, [limiting the context](https://twig.symfony.com/doc/2.x/tags/include.html). Adding data to your template means you'll need to add it to the global context.

### Adding data to all templates

The global context can be seen in `Grrr\Theme\Setup`. You can add data there, which will make it available to all templates.

### Adding data to a single template

After fetching the context in the PHP template, add the data before rendering the Twig template.

Example: we're using pagination for all archives, except the `example` post type:

```php
$context = Timber::get_context();

if (is_post_type_archive('example')) {
    $context['posts'] = new Timber\PostQuery([
        'post_type' => 'example',
        'pages_per_posts' => -1,
    ]);
} else {
    $context['posts'] = new Timber\PostQuery();
}

Timber::render('base.twig', $context, TWIG_CACHE_TTL);
```



 

### Limiting data in a template/partial

If you want to limit data in a template, you can render it with the `only` attribute. This can be good since a lot of simple partials don't need access to the global context, and can be rendered with simple arguments:

```twig
{% include 'partials/page-header.twig' with {
    title: post.title,
} only %}
```