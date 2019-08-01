When [flexible content](https://www.advancedcustomfields.com/resources/flexible-content/) is added to a page, it is available in the Twig templates via `post.meta('flexible_content')`.

### Add flexible content to a template

We have constructed a partial that will loop over all fields:

```twig
{% include 'partials/flexible-content.twig' with { 
    content: post.meta('flexible_content'),
} %}
```

This will automatically render the right flexible content partial. You can add it to any template using flexible content:

---

See also:

- @TODO add naming convention thingy...