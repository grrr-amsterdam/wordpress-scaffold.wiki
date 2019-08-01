WordPress has a [template hierarchy](https://developer.wordpress.org/themes/basics/template-hierarchy/), which means it will automatically look up templates based on which page is requested. 

Example: if you're requesting the configured front page, it will first look for a `front-page.php` file. If it's not there, it will fall back to templates lower in the hierarchy:

```sh
front-page.php -› template-<name>.php -› page-<slug>.php -› page-<id>.php -› page.php
```

See the [visual overview](https://wphierarchy.com/) to get a better impression.

[![WordPress template hierarchy](https://developer.wordpress.org/files/2014/10/Screenshot-2019-01-23-00.20.04.png)](https://developer.wordpress.org/files/2014/10/Screenshot-2019-01-23-00.20.04.png)