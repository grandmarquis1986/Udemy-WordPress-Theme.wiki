If I am building a custom, one-off website, I prefer to keep to hard code the menus. However, if you want a more flexible theme, you can control them from the WordPress Admin area.

To add the menu functionality, go to Functions.php and include the function: register_nav_menu('headerMenuLocation', 'Header Menu Location');

<img width="1100" alt="image" src="https://github.com/grandmarquis1986/Udemy-WordPress-Theme/assets/57111201/05ee1459-86a8-4982-bdc8-b27cd6dd4b34">

This code adds the Menu to the Appearance section of the Admin area:

<img width="300" alt="image" src="https://github.com/grandmarquis1986/Udemy-WordPress-Theme/assets/57111201/437b2846-e10a-4044-9f06-461e0039594a">

In Header.php the following function has been added in place of coding the menu in HTML: wp_nav_menu(array('theme_location' => 'headerMenuLocation'));
Notice that this function takes an array of arguments.

<img width="500" alt="image" src="https://github.com/grandmarquis1986/Udemy-WordPress-Theme/assets/57111201/bfb4c0d3-d308-4540-ae59-fecd8326e91b">

This is the change reflected in the theme:

<img width="500" alt="image" src="https://github.com/grandmarquis1986/Udemy-WordPress-Theme/assets/57111201/d5c32769-5aa4-4323-9d56-fcf7f2d1e5da">

The following code creates new menus in the admin area of the website:

<img width="600" alt="image" src="https://github.com/grandmarquis1986/Udemy-WordPress-Theme/assets/57111201/e62e70ce-6a94-4e24-9c17-660716911a02">

This is how the changes are reflected in the admin area: 

<img width="600" alt="image" src="https://github.com/grandmarquis1986/Udemy-WordPress-Theme/assets/57111201/edda9bfb-c9bb-49c2-9dfd-70093ab4d33a">

From there, edit the menu to your liking in the admin area:

<img width="900" alt="image" src="https://github.com/grandmarquis1986/Udemy-WordPress-Theme/assets/57111201/9017eb88-6cc6-49a1-8bf1-82ad54893481">

Once the menus have been adjusted in the admin area, the changes are reflected on the website:

<img width="300" alt="image" src="https://github.com/grandmarquis1986/Udemy-WordPress-Theme/assets/57111201/cae1d0e4-a18b-4690-8867-454ae4d60361">

A special note about creating Menus in the admin area... When a person is on a particular page, the page in the menu will be highlighted in yellow.
As the 'current-menu-item'. If you are creating menus in HTML then this feature will have to be added manually.



