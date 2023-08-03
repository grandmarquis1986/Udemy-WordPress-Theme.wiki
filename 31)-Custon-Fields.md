***YOU DON'T NEED THIS STEP WHEN USING EITHER OF THE PLUGINS LISTED BELOW***First you need to make sure that custom fields are supported for your theme. Do this by going to mu-plugins & university-post-typs.php. As a parameter in the 'supports' array add 'custom-fields".

<img width="600" alt="image" src="https://github.com/grandmarquis1986/Udemy-WordPress-Theme/assets/57111201/198400f7-6255-4a25-9313-dfa38e1c8c0d">

Next, from the Admin screen, go into a post & select the Options menu (3 dots in the upper right corner) > Preferences > Panels > Custom Fields.

Unfortunately, this is not an intuitive user experience, so a plugin is your best bet for using Custom Fields. The two industry standard plugins are (you only need one, and this course uses ACF):

1) Advanced Custom Fields (ACF) - Authored by WP Engine
2) CMB2 (Custom Metaboxes 2)

Once ACF is installed it will create a new option along the admin menu sidebar: 

<img width="350" alt="image" src="https://github.com/grandmarquis1986/Udemy-WordPress-Theme/assets/57111201/2674adbf-d00d-405f-8fc0-f30c546a3eb6">

It is important to note that in this example, the return date format will be Ymd because it will work with the PHP that will be written later. We are going to set this to be required, and we are only going to show this custom field if the Post type is equal to Event.

<img width="743" alt="image" src="https://github.com/grandmarquis1986/Udemy-WordPress-Theme/assets/57111201/7047fd17-5e9a-4df8-8405-96028ebbd5ae">

The rest of this section dealt with updating the dates on front-page.php of the upcoming events.

<img width="800" alt="image" src="https://github.com/grandmarquis1986/Udemy-WordPress-Theme/assets/57111201/03b034c1-d430-44db-989d-63f075922a5e">

In line 33 we created the variable $eventDate a new instance of the DateTime object with the parameter of the custom field 'event_date'. 

In line 34 we pulled out the month from $eventDate and echoed it onto the page.

In line 36 we did the same thing as line 34 but with the day.




