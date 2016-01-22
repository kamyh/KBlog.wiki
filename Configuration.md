## Configuration

### General informations

You have to configure some features to personalize your blog. To do so, go to file "/app/config/app.php" and change the following values:

* 'max_post_per_page' => 5,
* 'blog_title' => 'KBlog',
* 'blog_description' => 'KBlog is a mini CMS-Blog using Laravel 5',
* 'blog_slogant' => 'What we can do.',
* 'email' => 'paquito.quzman@example.com',
* 'name' => 'Paquito Guzman',
* 'linkedin' => 'http://linkedin.com/',
* 'twitter' => 'http://twitter.com/',
* 'github' => 'https://github.com/kamyh',
* 'languages' => ['fr' => 'Français', 'en' => 'English'],
* 'registering' => true,

The 'registering' allow you to deactivate the registering process.

------------------------------
### Databas access

Set you crendential in the .env file or directly from "/app/config/database.php" file 