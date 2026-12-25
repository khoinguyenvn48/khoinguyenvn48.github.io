source "https://rubygems.org"

# GitHub Pages gem: pins Jekyll, themes and plugins to the versions
# GitHub Pages uses. Update with `bundle update github-pages`.
gem "github-pages", group: :jekyll_plugins

# Needed to run `jekyll serve` on Ruby 3+
gem "webrick", "~> 1.8"

# Windows does not include zoneinfo files
platforms :mingw, :x64_mingw, :mswin do
  gem "tzinfo-data"
end
