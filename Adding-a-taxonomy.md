Taxonomies are used to add categories or tags to post types. We're using `TaxonomyAbstract` with sensible defaults, which is extended per taxonomy.

### Creating a taxonomy

- Create a class in `Grrr\Taxonomies`, extending `TaxonomyAbstract`
- Call the `register` function in `functions.php`

An example for a taxonomy class could be:

```php
namespace Grrr\Taxonomies;

class ExampleType extends TaxonomyAbstract {

    protected $_taxonomy           = 'example_type';
    protected $_slug               = 'type';
    protected $_name               = 'Example Types';
    protected $_singular_name      = 'Example Type';

    protected $_args = [
        'rewrite' => [
            'slug' => '<post_type_slug>/type',
        ],
    ];

}
```

For all available arguments of the underlying `register_taxonomy` used, view the WordPress [codex](https://codex.wordpress.org/Function_Reference/register_taxonomy) or [code reference](https://developer.wordpress.org/reference/functions/register_taxonomy/).

### Binding it to a post type

There are two ways to _bind_ a taxonomy to a post type:

- Specify the post type during taxonomy registration. It's the second parameter of the `register_taxonomy` method, and it can either be an array or a single post type.
- Add it to the `taxonomies` array while registering the post type.

We're using the second method, since that show in the post type itself which taxonomies it's using.

### Naming caveats

- The registered name cannot be longer than 32 characters
- It cannot contain hyphens like in post types, so we'll use underscores (`example_type`)