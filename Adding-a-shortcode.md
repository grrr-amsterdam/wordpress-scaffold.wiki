Shortcodes can be used inside WYSIWYG content. See the WordPress [codex](https://codex.wordpress.org/Shortcode_API) on shortcodes for more information.

### Adding a shortcode

Check the [footnote shortcode](https://github.com/grrr-amsterdam/wordpress-scaffold/tree/master/web/app/themes/wordpress-scaffold/lib/Grrr/Shortcodes) example in the repository. This will allow a user to add the following shortcode:

```
[footnote id="3"]
```

This in turn will render the `footnote.twig` template inside the WYSIWYG content:

```html
<a id="ref-3" class="footnote" href="#footnote-3" data-id="3" 
    data-handler="scrollTo" data-scroll-to-handle="footnote-3">3</a>
```
