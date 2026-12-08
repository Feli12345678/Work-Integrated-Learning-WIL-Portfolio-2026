# Zonke.me Platform — Front-End & UX Contributions

## 1. Problem Solved
-Some sections of the Zonke.me website still had the old "Olance" name. The blog section also needed improvements to make it easier for users to move between articles, search for content and save articles to read later.

## 2. What I Built (My Role)
- Updated the old "Olance" branding to "Zonke" in facility.blade.php and faq.blade.php.
- Refactored homepage layout alignment using CSS Flexbox and removed deprecated blog grid markup from the landing page (`blog.blade.php`).
- Built a JavaScript Back button on blog article pages, real-time article autocomplete search, a browser `localStorage` Save Article bookmark toggle, and a Recent Articles section.

## 3. Tech Stack Used
- Laravel Blade, PHP (`php artisan serve`)
- HTML5, CSS3 (Flexbox), JavaScript (`localStorage`)
- Git & GitHub

## 4. Result
- Standardized Zonke branding across core landing page sections and shipped 4 interactive blog UX features tested locally without errors.

## 5. How to Run or View
- Review implementation screenshots in `./screenshots/` and daily build logs in [`Daily-Log/`](../../Daily-Log).
- Run locally in a Laravel environment via `php artisan serve` and navigate to `/` and `/blogs`.
