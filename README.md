# Rails demo app

A Ruby on Rails application skeleton. The repository includes the Rails configuration, application directories and test setup; `config/routes.rb` currently does not define a root route.

Install Ruby and Bundler, then set up and start the app:

```sh
bundle install
bin/rails db:prepare
bin/rails server
```

See `.ruby-version` for the Ruby version and `config/database.yml` for database settings. Run the test suite with `bin/rails test`.
