In this lesson we create a new post type called Professors, and using Advanced Custom Fields (ACF) we learn about altering uploaded images from the WordPress defaults.
<br>
<br>
First we created the new post type of Professor in muplugins. Be sure to go to Permalinks in the Admin area and hit save for the changes to be implemented.
<br>
<br>
To start with, the Professor post type will use single.php as the template, so we created a new file: single-professor.php. And, to populate this file, we simply copied everything from single-event.php to use as a starting point.
<br>
<br>
Under the Professor profile area in Subjects Taught, we want that relationship to flow in both directions. For example, when you click on Biology from Professor Barksalot's profile page and you go to the Biology program, there you want to also see Professor Barksalot.
<br>
<br>
wp_reset_postdata(); -> Whenever you're going to run multiple queries on the same page you're going to want to use this function to reset the global post object back to the default query. Running this function on the Programs page allows us to not only see the related Professors but also the related upcoming Events.