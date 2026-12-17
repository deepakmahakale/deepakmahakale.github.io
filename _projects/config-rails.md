---
title: config-rails
section: gems
order: 2
gem: config-rails
downloads: 398
excerpt: >-
  Adds Rails credentials as a source for the config gem, so <code>Settings.x.y</code> can read from
  <code>Rails.application.credentials</code>.
image: /assets/images/projects/config-rails/usage.jpg
alt: Code showing a setting with a default in settings.yml and its secret value in Rails credentials
header:
  og_image: /assets/images/projects/config-rails/usage.jpg
links:
  - label: View on RubyGems
    url: https://rubygems.org/gems/config-rails
  - label: View on GitHub
    url: https://github.com/deepakmahakale/config-rails
status: Active
built_with: [Ruby, Rails, config]
started: December 2026
---

Rails encrypted credentials support for the [config](https://github.com/rubyconfig/config) gem.
`Settings` is loaded from your YAML files as usual, with `Rails.application.credentials` merged
on top. Keep defaults in YAML and secrets in credentials:

```ruby
# Gemfile
gem "config"
gem "config-rails"
```

```yaml
# config/settings.yml
stripe:
  api_base: https://api.stripe.com
  secret_key: ~
```

```yaml
# bin/rails credentials:edit
stripe:
  secret_key: sk_live_123
```

```ruby
Settings.stripe.api_base   # => "https://api.stripe.com"
Settings.stripe.secret_key # => "sk_live_123"
```

## How it loads

Sources are deep-merged in this order, later ones winning:

1. `config/settings.yml`
2. `config/settings/<env>.yml` and `config/environments/<env>.yml`
3. `*.local.yml`
4. `Config.extra_sources`
5. Rails credentials
6. `ENV`, when `Config.use_env` is on

Credentials are resolved the same way Rails resolves them, including per-environment files,
`RAILS_MASTER_KEY` and custom `config.credentials` paths. Works with Ruby 3.1+, Rails 7.1+ and
config 5.x.
