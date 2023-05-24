Out of the box, WordPress makes the homepage a generic blog listing displaying all the most recent blog posts. To adjust this, from the WordPress Admin area go to Settings > Reading and you can customize the setup.

<img width="800" alt="image" src="https://github.com/grandmarquis1986/Udemy-WordPress-Theme/assets/57111201/512b9b5f-ba05-4718-9ef4-ad6bcf77bf29">

When the "Static" option is selected, WordPress will be looking for front-page.php which will need to be in the root directory of the theme (in the theme folder). 


IMPORTANT NOTE: To edit how the user's name appears, in the WordPress Admin area go to Users area and select the user you wish to edit. Change the Nickname field and toggle the "Display Name publicly as" appropriately.

<img width="600" alt="image" src="https://github.com/grandmarquis1986/Udemy-WordPress-Theme/assets/57111201/528153ba-ac70-46eb-bed6-6c466f88d193">
<img width="600" alt="image" src="https://github.com/grandmarquis1986/Udemy-WordPress-Theme/assets/57111201/8019ee54-6cbc-4dd0-a9ab-cad2827cc47e">

Additional functions from this lesson:

the_author_posts_link();
the_time(); You can customize how the time is output by changing the arguments. The arguments can be found here: https://wordpress.org/documentation/article/customize-date-and-time-format/

get_the_category_list(', '); the argument is what will appear between the categories if there is more than one.


<img width="629" alt="image" src="https://github.com/grandmarquis1986/Udemy-WordPress-Theme/assets/57111201/57af138d-fa9c-4b37-a3d2-1bd9a698af34">

This code is from index.php:
<img width="1100" alt="image" src="https://github.com/grandmarquis1986/Udemy-WordPress-Theme/assets/57111201/fe330f42-7218-4322-bc2d-eadeed736ee2">



