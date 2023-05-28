Out of the box, WordPress comes with two post types: Posts & Pages.

<img width="250" alt="image" src="https://github.com/grandmarquis1986/Udemy-WordPress-Theme/assets/57111201/be6c0731-d330-43ed-9735-283490500eb6">

![image](https://github.com/grandmarquis1986/Udemy-WordPress-Theme/assets/57111201/be35c482-60ca-4dc6-bc28-7f3124c3f35c)

So what happens if you change themes? functions.php is NOT a good place to add Custom Post Types. This is better for Must Use Plugins. Must Us Plugins is located in the site's folder under Public > wp-content > mu-plugins. You may need to create this directory as it might not already be there. When you add files here, it does not matter what you name them; just name them something that will make sense to you.

This code (from wp-content > mu-plugins > university-post-types.php) controls our new post type, Events:
<img width="800" alt="image" src="https://github.com/grandmarquis1986/Udemy-WordPress-Theme/assets/57111201/5b94631a-9eb3-4188-9629-7a6eabf0e3c1">

Line 6 controls how the item is displayed in the Admin sidebar:

<img width="96" alt="image" src="https://github.com/grandmarquis1986/Udemy-WordPress-Theme/assets/57111201/e9b449ff-c31e-4eea-a276-5cde9f957b42">

Line 7 controls the text at the top of the screen when you select to add a new item:

<img width="265" alt="image" src="https://github.com/grandmarquis1986/Udemy-WordPress-Theme/assets/57111201/26aa72ae-6600-412c-8ca9-d07780e01bbb">

Line 8 controls the text at the top of the screen when you select to edit an item:

<img width="148" alt="image" src="https://github.com/grandmarquis1986/Udemy-WordPress-Theme/assets/57111201/bdba64de-2c18-4c58-bcb7-8e2b8e2b34ec">

Line 9 controls how the text is displayed in the Admin sidebar directly under the post-type heading:

<img width="106" alt="image" src="https://github.com/grandmarquis1986/Udemy-WordPress-Theme/assets/57111201/ca435b24-e797-4090-aa54-58d44cb4e6ca">


