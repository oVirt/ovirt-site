source "https://rubygems.org"
ruby RUBY_VERSION

# Hello! This is where you manage which Jekyll version is used to run.
# When you want to use a different version, change it below, save the
# file and run `bundle install`. Run Jekyll with `bundle exec`, like so:
#
#     bundle exec jekyll serve
#
# This will help ensure the proper Jekyll version is running.
# Happy Jekylling!

gem "jekyll", '~> 3'
gem "logger", "1.5.3"

group :jekyll_plugins do
  gem "activesupport", "~> 8.1.0"
  gem "kramdown-parser-gfm"
  gem "liquid", "~> 4.0", ">= 4.0.4"
  gem "jekyll-redirect-from"
  gem "jekyll-sitemap"
  gem "jekyll-paginate"
  gem "jekyll-coffeescript"
  gem "jekyll-seo-tag"
  # until our PR is accepted, see https://github.com/samvincent/jekyll-haml/pull/35
  gem 'jekyll-haml', :git => 'https://github.com/OSAS/jekyll-haml.git', :branch => 'haml_jekyll_context'
  gem "listen"
  gem "bootstrap-sass"
  gem "jekyll-font-awesome-sass"
  gem 'jekyll-analytics'
  gem 'jekyll-asciidoc'
  gem 'nokogiri', '~> 1.16'
end

# for syntax highlighting
gem 'coderay', '~> 1.1', '>= 1.1.2'

# for dot access to Hash members in HAML pages
gem 'hash_dot', '~> 2.4.2'

# for checking broken links
gem 'html-proofer', '3.19.3'

gem "webrick"
