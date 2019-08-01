The scaffold has the following requirements:

- **PHP 7.1+** with **Composer** 
- **Node 8+** with **Yarn** (used for front-end tooling)
- **Ruby 2.2+** with **Bundler** (used for deployments)

To run WordPress itself, you'll either need to..:

- Spin up the provided Docker container (_to be added shortly_)
- Have a web server like Apache or nginx with PHP and a MySQL/MariaDB server. A good starting point is [this guide](https://getgrav.org/blog/macos-mojave-apache-multiple-php-versions).

## Installation instructions

Here are some pointers if you're missing dependencies. This assumes you're using macOS and have [Homebrew](https://brew.sh/) installed. 

### PHP

Used to run WordPress, and to be able to use Composer. If you're missing it, it can installed via Homebrew:

```
$ brew install php
```

### Composer

Used for dependency management. View the [installation instructions](https://getcomposer.org/doc/00-intro.md#installation-linux-unix-macos), or install via Homebrew:

```
$ brew install composer
```

### Node

Used for running the front-end tooling. View the [installation instructions](https://nodejs.org/en/download/package-manager/), or install via Homebrew:

```
$ brew install node
```

You could also use [nvm](https://github.com/nvm-sh/nvm) for easier version management.

### Yarn

Yarn is used for package management. View the [installation guide](https://yarnpkg.com/en/docs/install#mac-stable), or install via Homebrew:

```
$ brew install yarn
```

### Ruby

macOS is bundled with a fixed Ruby version. This requires `sudo` if you want to install any packages, so it's recommended to use a custom version. It can installed via Homebrew:

```
$ brew install ruby
```

You could also use [rbenv](https://github.com/nvm-sh/nvm) for easier version management:

```
$ brew install rbenv
$ rbenv init
$ rbenv install <version>
```

### Bundler

Used for dependency management. View the [installation instructions](https://bundler.io/), or install as a Ruby gem:

```
$ gem install bundler
```
