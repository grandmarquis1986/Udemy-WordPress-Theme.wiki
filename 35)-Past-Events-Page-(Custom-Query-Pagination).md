This lesson focuses on the creation of a page which ONLY shows events from the past.
<br>
<br>
To make a new template file for a specific page, first create the page in the Admin section. In this case "Past Events." Now, to create the template file for that page, in the root of the theme directory, create a new file called page-(slug of the page you want to control) or page-past-events.php. From here we copy and pasted the code from archive-event.php and then made a few adjustments so it would pull the appropriate date.
<br>
<br>
<img width="900" alt="image" src="https://github.com/grandmarquis1986/Udemy-WordPress-Theme/assets/57111201/ef484021-0421-4d71-8581-b04fb8062c3d">
<br>
<br>
paginate_links(); only works with the default, URL based queries built into WordPress. To get this to function to work you have to give it specific arguments related to your custom query.
<br>
<br>
header.php was updated to show the Event link at the top of the page highlighted in yellow when a past event was being viewed. This was done by adding an OR condition to the if statement.
<br>
<br>
<img width="700" alt="image" src="https://github.com/grandmarquis1986/Udemy-WordPress-Theme/assets/57111201/5607405d-c05e-4552-befb-a761556f2ad6">
<br>
<br>
Updated archive-event.php to include a link to the past events: 
<br>
<br>
<img width="1000" alt="image" src="https://github.com/grandmarquis1986/Udemy-WordPress-Theme/assets/57111201/a1c1a031-12fa-4e24-8709-69de76b48bfa">
