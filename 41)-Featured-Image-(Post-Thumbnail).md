By default, themes DO NOT support the Featured Image function. 
<br>
<br>
add_theme_support('post-thumbnails'); - This function enables Featured Images on Blog post types. If you want to add it to custom post types, you'll need to do that for each custom post type where you want it enable. For this lesson, we enabled it on Professors by going to the mu-plugins folder and editing the file university-post-types.php. In line 44 we added 'thumbnail' to the 'supports' array.
<br>
<br>
<img width="800" alt="image" src="https://github.com/grandmarquis1986/Udemy-WordPress-Theme/assets/57111201/0a708adc-1ea3-4b6e-a953-62d416007532">
<br>
<br>
the-post-thumbnail(); - This function displays the feautred image that was set for the post.
<br>
<br>
From here we added the Professor's image to both single-professor.php and single-program.php.
<br>
<br>
add_image_size(); - This function lets you add image sizes beyond what WordPress will do automatically, and it takes several arguments: the nickname you want to give this image size, how many pixels wide, how many pixels tall, do you want to crop the image or not (true or false). By default, WordPress crops into the center of the photo. See Line 20 for an example. Also, it is important to note that once these new size are established, WordPress will only use it going forward. WordPress WILL NOT apply it retroactively to photos that are already in wp-content > uploads.
<br>
<br>
<img width="800" alt="image" src="https://github.com/grandmarquis1986/Udemy-WordPress-Theme/assets/57111201/a94b5d10-97a0-48ba-b27d-96ecc2b5d94c">
<br>
<br>
If you have images already in your uploads folder to which you would like the apply the new sizes, you can accomplish that with the Regenerate Thumbnails plugin.
<br>
<br>
<img width="400" alt="image" src="https://github.com/grandmarquis1986/Udemy-WordPress-Theme/assets/57111201/81956689-fc79-4657-bc7c-3ba09990a774">
<br>
<br>
Once installed, you can go the Admin section > Tools > Regenerate Thumbnails.
<br>
<br>
<img width="300" alt="image" src="https://github.com/grandmarquis1986/Udemy-WordPress-Theme/assets/57111201/b0d551f0-d90d-42bb-9bd0-d3da1af99c68">


