---
title: DumbPasswords
section: projects
order: 3
excerpt: >-
  A tongue-in-cheek password awareness tool. Enter your name, birthday and pet's name, and it generates the
  predictable passwords you might actually use, rates each one and roasts it.
image: /assets/images/projects/dumbpasswords/home.jpg
card_image: /assets/images/projects/dumbpasswords.jpg
alt: DumbPasswords home page with sample weak passwords and their ratings
header:
  og_image: /assets/images/projects/dumbpasswords/home.jpg
built_with: [Ruby on Rails 8, Hotwire, Tailwind CSS, SQLite, Kamal]
started: 2025
gallery:
  - url: /assets/images/projects/dumbpasswords/try-it.jpg
    image_path: /assets/images/projects/dumbpasswords/try-it.jpg
    alt: The Try It Now form, asking for a name, date of birth and pet's name
    title: Try it
  - url: /assets/images/projects/dumbpasswords/pricing.jpg
    image_path: /assets/images/projects/dumbpasswords/pricing.jpg
    alt: Free and Pro pricing plans
    title: Pricing
---

Most people's passwords are built from the same few things: a name, a birth year, a pet and an
exclamation mark. DumbPasswords makes that point by guessing them.

## How it works

1. **Enter personal info:** your name, date of birth and, optionally, your pet's name. Nothing
   sensitive.
2. **See the dumb passwords:** it generates the combinations you might actually be using, like
   `fluffy123`, `john1990!` and `FluffyJohn90`.
3. **Learn from them:** each password gets a strength rating from Very Weak to Fair, and a caption
   that roasts it. Pro users can export the list to Excel or PDF and keep a history.

It's satire with a point: if a password can be guessed from your Instagram, use a password
manager instead.

The first version was a Next.js prototype; the app is now built with Rails 8.
