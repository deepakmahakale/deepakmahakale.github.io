---
title: Rails Credentials Web
section: gems
order: 1
gem: rails_credentials_web
downloads: 660
excerpt: >-
  A web UI for Rails encrypted credentials. Browse, add and edit secrets with masked values, notes and rotation
  reminders instead of hand-editing YAML.
image: /assets/images/projects/rails-credentials-web/secrets.jpg
alt: Rails Credentials Web listing secrets with their types, last-changed times and Rotate soon / Rotate now highlights
header:
  og_image: /assets/images/projects/rails-credentials-web/secrets.jpg
links:
  - label: View on RubyGems
    url: https://rubygems.org/gems/rails_credentials_web
  - label: View on GitHub
    url: https://github.com/deepakmahakale/rails_credentials_web
status: Active
built_with: [Ruby, Rails engine]
started: December 2026
---

Mount it in your app, open `/credentials`, and browse, add and edit secrets without hand-editing
YAML in `bin/rails credentials:edit`.

## Features

- **Every credentials file as a tab:** the shared `config/credentials.yml.enc` plus each
  per-environment file. Files without a key show a lock.
- **Values stay masked.** They're never rendered into the page; reveal, copy and edit each fetch a
  single value.
- **Nested keys as dotted paths** (`aws.access_key_id`), with search and a type for each value:
  String, Multiline, URL, Number, Boolean or List.
- **Safe edits:** a change touches only the lines that hold that value, so comments and layout
  elsewhere are kept, and every write is parsed back and checked before it's saved.
- **Notes, last-changed times** and **Rotate soon / Rotate now** highlights for stale secrets.
- **An activity log** of who changed which secret and when, with a History button on every secret.
- **Change requests:** propose a change and have someone else with the key approve a masked diff,
  required for chosen files such as production.
- **A CI check** that fails on secrets due for rotation and on pending change requests.

## Install

```ruby
# Gemfile
gem "rails_credentials_web", group: :development
```

```sh
bundle install
bin/rails g rails_credentials_web:install
```

Restart your server and open <http://localhost:3000/credentials>. By default it only answers
local requests in development.
