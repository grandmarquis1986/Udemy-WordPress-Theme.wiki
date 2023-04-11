The global headers and footers for a theme are controlled by two files in the theme folder: header.php & footer.php. These two sections can be inserted into the website by calling their corresponding functions: get_header(); AND get_footer();

## Loading CSS in WordPress

In the header.php file in the HTML Head section, you'll need to include the function wp_head();. This gives WordPress the final say as to what goes into the head section of the HTML.

<img width="400" alt="image" src="https://user-images.githubusercontent.com/57111201/231050941-35c08cb0-6ffc-459e-95fd-7b0165f8c3b9.png">

At this point, it is also necessary that you create a file called functions.php in the theme's folder. In this file you add the action to load the style sheet via the add_action();

**Add_action();** This function is looking for 2 arguments. The first is a specific WordPress hook, the second is the function that you create. You could also look at the function like this: 

add_action('at this particular moment/WordPress hook', 'do this/run this function')

**wp_enqueue_style();** loads the stylesheet and it takes 2 arguments The first is simply a nickname that will make sense to the developer. The second points to the location of the stylesheet.

**wp_enqueue_script();** works the same way as wp_enqueue_style except it is for JavaScript.

Finally, in footer.php you'll want to include, right before you close out the html body tag, the function wp_footer(); This gives WordPress the final say as to what goes in the footer section of the website.

<img width="400" alt="image" src="https://user-images.githubusercontent.com/57111201/231054409-65796b63-a990-4ba4-b38b-4a1bd2624caa.png">



