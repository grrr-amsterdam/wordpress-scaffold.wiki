Since we're using Twig templates, we'll need to instruct WordPress to look for the right Twig templates. This means we're still using the template lookup systems used by WordPress (see [WordPress template hierarchy](WordPress-template-hierarchy)). In those PHP files, we guide WordPress to the templates we want.

Here's an example of `single.php`. This will first check if there's a specific template for the requested post type, and then fall back to `single.twig` if there isn't:

```php
$context = Timber::get_context();
$context['templates'] = [
    'single-' . $post->post_name . '.twig',
    'single.twig',
];;
Timber::render('base.twig', $context);
```