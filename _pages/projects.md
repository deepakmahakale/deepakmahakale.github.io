---
title: Projects
permalink: /projects.html
description: >
  Projects by Deepak Mahakale: Screenshot Editor / Code Image Generator, Wordle in Shell, DumbPasswords, Job Portal, the Rails Credentials Web, config-rails
  and Spree Purchase Order gems, and the ror.tips and kamal.wiki blogs.
blogs:
  - title: ror.tips
    excerpt: A blog of Ruby on Rails tips. No-nonsense solutions to Ruby and Rails problems, short and to the point.
    url: https://ror.tips
    btn_label: Read the blog
    btn_class: btn--primary
  - title: kamal.wiki
    excerpt: An unofficial wiki-style blog for Kamal, with practical tips and fixes for deploying with Kamal.
    url: https://kamal.wiki
    btn_label: Read the blog
    btn_class: btn--primary
archived:
  - title: Spree Purchase Order
    excerpt: A Ruby gem that adds Purchase Order as a payment method in Spree Commerce.
    url: /projects/spree-purchase-order/
    btn_label: Details
    btn_class: btn--inverse
  - title: Social Birthdays Export
    excerpt: A Chrome extension that pulls birthdays from Facebook into a CSV you can import into Google Calendar.
    url: https://chrome.google.com/webstore/detail/social-birthdays-export/enpcedkgdcblopaldlgcajgebojbnhao
    btn_label: Chrome Web Store
    btn_class: btn--inverse
  - title: Facebook Birthday Export
    excerpt: A Python script that parses birthdays from Facebook's HTML and generates a CSV for Google Calendar.
    url: https://github.com/deepakmahakale/facebook_birthday_export
    btn_label: View on GitHub
    btn_class: btn--inverse
  - title: Wanda
    excerpt: A gem to upgrade a Rails application to the recommended Ruby and Rails versions with one command.
    url: https://github.com/deepakmahakale/wanda
    btn_label: View on GitHub
    btn_class: btn--inverse
  - title: AI Rails Assistant
    excerpt: A Chrome extension that used OpenAI models to help debug Rails errors.
    url: https://github.com/deepakmahakale/ai-rails-assistant
    btn_label: View on GitHub
    btn_class: btn--inverse
  - title: Matrimony
    excerpt: A Rails app for matrimonial profiles, with religion, caste, location, qualification and occupation details.
    url: https://github.com/deepakmahakale/matrimony
    btn_label: View on GitHub
    btn_class: btn--inverse
---

Things I've built and maintain. Most of my open source work is upstream though.
I've contributed to [Rails](https://github.com/rails/rails/commits?author=deepakmahakale),
[Spree](https://github.com/spree/spree/commits?author=deepakmahakale) and
[many other projects](https://github.com/pulls?q=author%3Adeepakmahakale+is%3Apr+is%3Amerged+-user%3Adeepakmahakale).

{% include project_cards.html section="projects" %}

## Ruby gems

<span class="gem-downloads-total">46,798</span> total downloads on [RubyGems](https://rubygems.org/profiles/deepakmahakale).

{% include project_cards.html section="gems" %}

## Blogs

{% include feature_row id="blogs" %}

## No longer maintained

Kept here for reference.

{% include feature_row id="archived" %}

{% include gem_downloads.html %}
