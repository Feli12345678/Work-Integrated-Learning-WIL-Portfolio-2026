# 25 09 2026

I updated the main landing page of the Zonke.me website by removing the "Our Latest Blog Post" section. I located the `blog.blade.php` template file inside `resources/views/templates/basic/sections/` and commented out the section markup ({{-- ... --}})  so that the blog grid no longer displays on the home page while keeping the original code preserved for future use.

**Evidence:**
- [Before Commenting Out Blog Section (`blog.blade.php`)](./before-blog-section.png)
- [After Commenting Out Blog Section (`blog.blade.php`)](./after-blog-section.png)
