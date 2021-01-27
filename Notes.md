`xcrun gem install --user-install bundler jekyll`

Had to update local install on macOS.

Changed Gemfile to include:

`gem "github-pages", "~> 211", group: :jekyll_plugins`

The `211` came from the `github-pages` entry on the [Dependency Versions page](https://pages.github.com/versions/), linked to from https://docs.github.com/en/github/working-with-github-pages/creating-a-github-pages-site-with-jekyll

To get around missing header files, had to call `bundle` via `xcrun` (see https://stackoverflow.com/questions/51263768/gem-install-fatal-error-ruby-config-h-file-not-found-in-mojave)

`sudo xcrun bundle install`