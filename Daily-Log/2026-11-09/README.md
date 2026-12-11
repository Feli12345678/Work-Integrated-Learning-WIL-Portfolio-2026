# 09 November 2026

I added a Save Article button on the blog article page by updating the Laravel Blade files (blog_details.blade.php and blogs.blade.php). The feature allows users to save articles they want to read again later. I used JavaScript localStorage to keep the saved articles in the browser, even after refreshing the page. I tested the feature by saving an article, refreshing the page to check if it was still saved, and then removing it from the saved list. This helped me learn how to add useful features to a website.

**Evidence:** - [Save Article Button UI](./save-article-button-ui.png)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;- [Browser `localStorage` Persistence Check](./save-article-localstorage.png)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;- [Saved State Toggle Verification](./saved-article-state-toggle.png)

