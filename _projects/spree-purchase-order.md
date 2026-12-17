---
title: Spree Purchase Order
section: gems
order: 3
gem: spree_purchase_order
downloads: 45,740
excerpt: Adds Purchase Order as a payment method in Spree Commerce. No longer maintained.
image: /assets/images/projects/spree-purchase-order/install.jpg
alt: Installing spree_purchase_order and adding the Purchase Order payment method
header:
  og_image: /assets/images/projects/spree-purchase-order/install.jpg
links:
  - label: View on RubyGems
    url: https://rubygems.org/gems/spree_purchase_order
  - label: View on GitHub
    url: https://github.com/deepakmahakale/spree_purchase_order
status: No longer maintained
built_with: [Ruby, Spree Commerce]
started: November 2016
---

A Spree extension for B2B stores that let customers pay by purchase order. Add the
**Purchase Order** payment method in the admin, and customers can choose it at checkout and
enter a PO number and organization name instead of paying by card. Payments can then be
completed or voided from the admin.

## Install

```ruby
# Gemfile
gem "spree_purchase_order"
```

```sh
bundle install
bundle exec rails g spree_purchase_order:install
```

Then restart your server and add a payment method with the
`Spree::PaymentMethod::PurchaseOrder` provider.
