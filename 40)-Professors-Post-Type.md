In this lesson we create a new post type called Professors, and using Advanced Custom Fields (ACF) we learn about altering uploaded images from the WordPress defaults.
<br>
<br>
First we created the new post type of Professor in muplugins. Be sure to go to Permalinks in the Admin area and hit save for the changes to be implemented.
<br>
<br>
To start with, the Professor post type will use single.php as the template, so we created a new file: single-professor.php. And, to populate this file, we simply copied everything from single-event.php to use as a starting point.
<br>
<br>
Under the Professor profile area in Subjects Taught, we want that relationship to flow in both directions. For example, when you click on Biology from Professor Barksalot's profile page and you go to the Biology program, there you want to also see Professor Barksalot. We did this in the ACF plugin by adding an OR condition in the Field Group of Related Programs.
<br>
<br>
wp_reset_postdata(); -> Whenever you're going to run multiple queries on the same page you're going to want to use this function to reset the global post object back to the default query. Running this function on the Programs page allows us to not only see the related Professors but also the related upcoming Events.
<br>
<br>
<img width="800" alt="image" src="https://github.com/grandmarquis1986/Udemy-WordPress-Theme/assets/57111201/e2923bc8-1ff5-4be9-96f4-b5e7bd50cd4e">
