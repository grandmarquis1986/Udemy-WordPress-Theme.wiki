In this lesson we create a brand new post type: Program. These would be majors student can select.
<br>
<br>
First, in the mu-plugins folder we go to university-post-types.php and copy and past the code that registered the Event post type. From there we can make the few tweaks for the Programs post type.
<br>
<br>
<img width="800" alt="image" src="https://github.com/grandmarquis1986/Udemy-WordPress-Theme/assets/57111201/83e29f4c-06a3-462a-85b2-7e817fc10829">
<br>
<br>
Now that the new post type is registered, don't forget to go to Admin > Settings > Permalinks and hit Save. This will force WordPress to update the permalink structure.
<br>
<br>
At this point, a Program post type will be powered by single.php, so it is necessary to create a dedicated template file just for program posts. To do that, in the theme directory create a new file called single-program.php. Now in the new file, we copied the code from singe-event.php, pasted it in and made necessary adjustments.
<br>
<br>
We also created an archive for the Program post type in the theme directory: archive-program.php. The code from archive-event.php was copied and pasted in, and then adjustments were made as needed.
<br>
<br>
Next we wanted to change how the information was displayed. We wanted the information to appear alphabetically, and we wanted ALL the results to be on a single page. Rather than write a brand new custom query, we simply manipulated the default query in functions.php.
<br>
<br>
<img width="800" alt="image" src="https://github.com/grandmarquis1986/Udemy-WordPress-Theme/assets/57111201/460bdfa5-76b1-474f-925f-5b26e542f621">
<br>
<br>
Next, in the Admin area we created a new custom field called Related Program.
<br>
<br>
<img width="800" alt="image" src="https://github.com/grandmarquis1986/Udemy-WordPress-Theme/assets/57111201/9a0a4f42-ef61-4bb4-8b1d-3e4b99aeccb2">

