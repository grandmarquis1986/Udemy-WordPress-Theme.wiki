In this lesson we manipulated the page.php file. 

site_url(); was used in hrefs (links) to get the base URL of the site rather than hard coding it (especially useful when transferring from dev environment to live).

add_action('after_setup_theme', 'university_features'); and with the university_features(); we added the

add_theme_support('title-tag'); to get the title of the page on the browser tab
<img width="400" alt="image" src="https://user-images.githubusercontent.com/57111201/232664570-ace0cbd5-c5e9-4073-b6e6-bd992f9b9d5f.png">
