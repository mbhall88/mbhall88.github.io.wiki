To view the development version of the blog, which is where my drafts are kept, follow these steps.  

## Install prerequisites

### RubyGems
You need RubyGems installed. You can check if you have it installed by running `gem -v`. If not, follow [these instructions](https://rubygems.org/pages/download) to install.

If you have it installed already I would recommend upgrading
```sh
# may need to be administrator or root
gem update --system
```

Once you have that installed you need to install [`bundler`](https://bundler.io/).

```sh
gem install bundler
```

## Clone

Clone the repository locally and change on to the `dev` branch.

```sh
git clone https://github.com/mbhall88/mbhall88.github.io.git
cd mbhall88.github.io
git checkout dev
```

## Install page dependencies
From the repository root directory.
```sh
bundle install
```

## Serve locally
```sh
bundle exec jekyll serve
```

You can now view the page at http://localhost:4000