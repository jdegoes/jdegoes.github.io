# About

This my personal blog, a work-in-progress.

It uses Jekyll and was originally based off [Minimal Mistakes](https://mmistakes.github.io/minimal-mistakes).

## Build and preview

Use a current Ruby and Bundler. On macOS, select Homebrew Ruby instead of the older system Ruby:

```sh
export PATH="$(brew --prefix ruby)/bin:$PATH"
```

Install dependencies into this checkout so they survive temporary-directory cleanup:

```sh
bundle config set --local path .bundle/gems
bundle install
bundle exec jekyll build --disable-disk-cache
bundle exec jekyll serve --disable-disk-cache
```

The preview runs at `http://localhost:4000`. Restart it after changing `_config.yml`.

`.bundle/` and `Gemfile.lock` are ignored. If an old local lockfile prevents installation with the current Ruby/Bundler, refresh it once with `BUNDLE_VERSION=system bundle update --all`, then use `bundle install` normally.

