From the Admin menu, Posts > Edit a particular post, and along the right hand side you'll see a place to put an Excerpt. 

<img width="350" alt="image" src="https://github.com/grandmarquis1986/Udemy-WordPress-Theme/assets/57111201/5404702a-10bf-46a5-9149-ced6deff672c">

To read an excerpt if there is one, or just trim the content if there was no excerpt, the following code was used on front-page.php.

<img width="800" alt="image" src="https://github.com/grandmarquis1986/Udemy-WordPress-Theme/assets/57111201/7200c25a-9fc9-4163-bfa3-12d8ccb7069e">

To get excerpts to appear in custom post tyeps (in this case the Events type), go to mu-plugins and edit the university-post-types.php file. On the line for 'supports' be sure to add 'excerpt' to the array. 

<img width="800" alt="image" src="https://github.com/grandmarquis1986/Udemy-WordPress-Theme/assets/57111201/770721d9-e537-4afd-af28-2c37c44a57fa">

In the 'supports' array, 'editor' refers to the modern WP editor. Otherwise, it will just display in the classic WP editor.

Finally, in this lesson we adjusted the header menu so that when an event or the event archive page is displayed, Event stays highlighted in yellow in the header menu. This code is on line 27 of header.php.

<img width="800" alt="image" src="https://github.com/grandmarquis1986/Udemy-WordPress-Theme/assets/57111201/1fc8b60c-207b-416c-b8b4-3c74400fad80">

