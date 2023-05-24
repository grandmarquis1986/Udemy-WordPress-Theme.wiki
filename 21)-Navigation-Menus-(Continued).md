This lesson covers how to have the page you are on highlighted in yellow on the menu. Again, this functionality is automatically included in WordPress when using the dynamic menus (see Lesson 21). However, it must be added manually if the menus are hardcoded in HTML. The lesson focuses on the code below:
 
<img width="1100" alt="image" src="https://github.com/grandmarquis1986/Udemy-WordPress-Theme/assets/57111201/73423900-a312-4488-a6d2-b0dd4177ec31">


What this function checks 1 of 2 things:

The is_page('about-us') checks to see if the current page has the same slug as listed in the argument. Alternatively, it will check to see if the current page has a parent with the function: wp_get_post_parent_id(0) == 14. This function checks to see if the current page's parent is equal to 14 (The zero in the argument tells WordPress that it is inquiring about the current page). If either of those two conditions are true, then it will echo out the class of 'current-menu-item' which corresponds to the CSS.