The global headers and footers for a theme are controlled by two files in the theme folder: header.php & footer.php. These two sections can be inserted into the website by calling their corresponding functions: get_header(); AND get_footer();

Loading CSS in WordPress

In the header.php file in the HTML Head section, you'll need to include the function wp_head();. This gives WordPress the final say as to what goes into the head section of the HTML.

<img width="182" alt="image" src="https://user-images.githubusercontent.com/57111201/231050941-35c08cb0-6ffc-459e-95fd-7b0165f8c3b9.png">


