---
layout:
  width: default
  title:
    visible: true
  description:
    visible: false
  tableOfContents:
    visible: true
  outline:
    visible: true
  pagination:
    visible: true
  metadata:
    visible: true
  tags:
    visible: true
  actions:
    visible: true
  anchors:
    visible: true
---

# 👩‍🏫 Project

The demo project can be found at the following URL:

[https://github.com/Lakshan-Madushanka/laravel-comments](https://github.com/Lakshan-Madushanka/laravel-comments)

### Installation

Clone the repository,

```bash
git clone https://github.com/Lakshan-Madushanka/laravel-comments-demo.git
```

Create .env file and copy the .env.example file content.

Install composer dependencies,

```bash
composer install
php artisan commenter:install
php artisan migrate --seed
```

Install npm dependencies and run dev server,

```bash
npm install
npm run dev
```
