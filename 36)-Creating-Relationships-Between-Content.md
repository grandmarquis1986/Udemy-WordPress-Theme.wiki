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
<img width="800" alt="image" src="https://github.com/grandmarquis1986/Udemy-WordPress-Theme/assets/57111201/4ed0f2fd-d472-4e3e-a54e-94786056ed0c">
<br>
<br>
And we set it only to display in the post type of Event.
<br>
<br>
<img width="800" alt="image" src="https://github.com/grandmarquis1986/Udemy-WordPress-Theme/assets/57111201/16f2337f-b106-4879-9f00-6329663b7f18">
<br>
<br>
Next, within the event you can relate it to different Programs.
<br>
<br>
<img width="900" alt="image" src="https://github.com/grandmarquis1986/Udemy-WordPress-Theme/assets/57111201/1c76b0f5-ba74-4229-aa6a-e3f0764af93b">
<br>
<br>
Finally, beginning with line 44 lines were added to the code to filter the results. If (line 48) there were values in the database field of related_programs, the the foreach (line 54) loop would display each of them. If there were no values in the database field of related_programs, then no related programs info would appear at the bottom of the page.
<br>
<br>
<img width="900" alt="image" src="https://github.com/grandmarquis1986/Udemy-WordPress-Theme/assets/57111201/cd2bbf26-c6d1-4c2c-b56f-100c3acfd8c1">
<br>
<br>
<img width="800" alt="image" src="https://github.com/grandmarquis1986/Udemy-WordPress-Theme/assets/57111201/9a0a4f42-ef61-4bb4-8b1d-3e4b99aeccb2">

