Copied directly from the course:
<br>
<br>
Our Page Banner function works well in many situations, however, when used on an archive page (for example the All Events page/query) if the first event in the list of events has a background image our code can get confused and try to use it as the banner for the entire Archive page.
<br>
<br>
To fix this and avoid potential errors in the next lesson, I want you to make a modification to your page banner function code right now. Essentially, inside the if condition where we check to see if the current post has a banner image custom field value or not... we want to add two more conditions to make sure the current query is not an archive or a blog listing. Below is the updated top half portion of our pageBanner function:
<br>
<br>
<img width="600" alt="image" src="https://github.com/grandmarquis1986/Udemy-WordPress-Theme/assets/57111201/ee1c5e34-5279-49ca-b6c0-8a604db41c33">
<br>
<br>
The **AND !is_archive() AND !is_home()** is the new addition / fix.
<br>
<br>
Thanks!
Brad