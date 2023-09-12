This lesson focuses on changes the default, URL based queries in WordPress (ie https://fictionaluniversity2023.local/events/). In this case, the word "events" is the query. This is done in the functions.php file.

In the image below, the if statement is checking for 3 conditions: <br><br>
1) !is_admin - makes sure this is not a page in the admin section<br>
2) is_post_type_archive('event') - makes sures this is an archive post type specifically for the condition 'event'<br>
3) $query->is_main_query() - this looks inside the query object and runs the function is_main_query(). is_main_query() will default to TRUE if the query in question is the default URL based query. This final condition keeps you from accidentally manipulating a custom query.
<br>
<br>
This if statement ensures that it ONLY runs on our intended URL (https://fictionaluniversity2023.local/events/).
<br>
See Lesson 33 for specifics or the rest of code as this code was copied and pasted from work done in that lesson.
<br>
<img width="1200" alt="image" src="https://github.com/grandmarquis1986/Udemy-WordPress-Theme/assets/57111201/f15d564e-973e-481a-a4d5-4e9889e0cd65">
<br>
<br>
<img width="1200" alt="image" src="https://github.com/grandmarquis1986/Udemy-WordPress-Theme/assets/57111201/b255e506-5b4b-4c2f-b59f-21f7de308faf">
