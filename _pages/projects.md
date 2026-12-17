---
title: Projects
permalink: /projects.html
description: >
  Projects by Deepak Mahakale: Screenshot Editor / Code Image Generator, Wordle in Shell, DumbPasswords, Job Portal, the Rails Credentials Web, config-rails
  and Spree Purchase Order gems, and the ror.tips and kamal.wiki blogs.
projects:
  - title: Screenshot Editor / Code Image Generator
    image_path: /assets/images/projects/code-image-generator.jpg
    alt: Code Image Generator editor with a Ruby class on a purple gradient and the style settings panel
    excerpt: Turn code into polished, shareable images for social media, docs or slides, with a choice of themes, languages and styles.
    url: https://edit.deepakmahakale.com/
    btn_label: Open the app
    btn_class: btn--primary
  - title: Wordle in Shell
    image_path: /assets/images/projects/wordle.jpg
    alt: A finished game of Wordle in a terminal, solved in three guesses
    excerpt: Play Wordle in your shell. No install, no gems, no dependencies.
    url: https://deepakmahakale.com/wordle/
    btn_label: Play it
    btn_class: btn--primary
  - title: DumbPasswords
    image_path: /assets/images/projects/dumbpasswords.jpg
    alt: DumbPasswords home page with sample weak passwords and their ratings
    excerpt: >-
      A tongue-in-cheek password awareness tool. Enter your name, birthday and pet's name, and it generates the
      predictable passwords you might actually use, rates each one and roasts it.
    url: https://github.com/deepakmahakale/dumbpasswords
    btn_label: View on GitHub
    btn_class: btn--primary
  - title: Job Portal
    image_path: /assets/images/projects/job-portal.jpg
    alt: Job Portal home page with a job search bar and a list of recent jobs
    excerpt: A job board where people search listings by title, keyword and location, and apply to recent openings.
gems:
  - title: Rails Credentials Web
    excerpt: >-
      A web UI for Rails encrypted credentials. Browse, add and edit secrets with masked values, notes and rotation
      reminders instead of hand-editing YAML.<br>
      <strong><span class="gem-downloads" data-gem="rails_credentials_web">660</span> downloads</strong>
    url: https://rubygems.org/gems/rails_credentials_web
    btn_label: View on RubyGems
    btn_class: btn--primary
  - title: config-rails
    excerpt: >-
      Adds Rails credentials as a source for the config gem, so <code>Settings.x.y</code> can read from
      <code>Rails.application.credentials</code>.<br>
      <strong><span class="gem-downloads" data-gem="config-rails">398</span> downloads</strong>
    url: https://rubygems.org/gems/config-rails
    btn_label: View on RubyGems
    btn_class: btn--primary
  - title: Spree Purchase Order
    excerpt: >-
      Adds Purchase Order as a payment method in Spree Commerce. No longer maintained.<br>
      <strong><span class="gem-downloads" data-gem="spree_purchase_order">45,740</span> downloads</strong>
    url: https://rubygems.org/gems/spree_purchase_order
    btn_label: View on RubyGems
    btn_class: btn--inverse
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
    url: https://github.com/deepakmahakale/spree_purchase_order
    btn_label: View on GitHub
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

{% include feature_row id="projects" %}

## Ruby gems

<span class="gem-downloads-total">46,798</span> total downloads on [RubyGems](https://rubygems.org/profiles/deepakmahakale).

{% include feature_row id="gems" %}

## Blogs

{% include feature_row id="blogs" %}

## No longer maintained

Kept here for reference.

{% include feature_row id="archived" %}

<script>
  // Refresh the download counts from RubyGems; the numbers above are the fallback.
  (function () {
    var spans = document.querySelectorAll(".gem-downloads");
    var total = document.querySelector(".gem-downloads-total");
    var fmt = function (n) { return n.toLocaleString("en-US"); };
    Promise.all(Array.prototype.map.call(spans, function (el) {
      return fetch("https://rubygems.org/api/v1/gems/" + el.dataset.gem + ".json")
        .then(function (r) { return r.ok ? r.json() : Promise.reject(); })
        .then(function (d) { el.textContent = fmt(d.downloads); return d.downloads; })
        .catch(function () { return parseInt(el.textContent.replace(/,/g, ""), 10) || 0; });
    })).then(function (counts) {
      if (total) total.textContent = fmt(counts.reduce(function (a, b) { return a + b; }, 0));
    });
  })();
</script>
