A default WordPress queries automatically queries the database based on the URL. 

A custom WordPress query allows you to load whatever you want, wherever you want regardless of where your are (the URL).

Begin creating a custom query with a variable such as: $homepagePosts = new WP_Query();

A good habit is to, after a custom query, run the function wp_reset_postdata(); This cleans "cleans up" after the custom query and gets things reset for the next query.

<img width="1100" alt="image" src="https://github.com/grandmarquis1986/Udemy-WordPress-Theme/assets/57111201/6a315510-c2ec-47a6-b9a1-9b57df634dcc">


*This lesson focuses on the front-page file, specifically lines 49-69 from the screenshot above.