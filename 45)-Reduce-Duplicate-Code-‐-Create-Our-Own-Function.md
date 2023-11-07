This top section of code (from single-professor.php) appears on nearly every page type, and so much duplication can make the code hard to work with, so we are going to change this.
<br>
<br>
<img width="800" alt="image" src="https://github.com/grandmarquis1986/Udemy-WordPress-Theme/assets/57111201/9f62a35f-99ee-43d3-a349-31b3fcc4ea2b">
<br>
<br>
We will take the code from the above image, and we will create a new function called pageBanner in functions.php:
<br>
<br>
<img width="800" alt="image" src="https://github.com/grandmarquis1986/Udemy-WordPress-Theme/assets/57111201/c5d7de81-4c43-4b30-abc4-f3f531901251">
<br>
<br>
This gives us the same result as before on single-professor.php.
<br>
<br>
This brings us to creating custom pages from while still using the same function. To do this, we will go to line 5 from the above screenshot, and start adding php logic. We will create different arguments that can be passed in our pageBanner function. In this case we will use title, subtitle and photo.
<br>
<br>
<img width="800" alt="image" src="https://github.com/grandmarquis1986/Udemy-WordPress-Theme/assets/57111201/cb213896-8a4d-4b7a-b061-9cd90130cc0a">
<br>
<br>
Each of these arguments are referenced in the code. Title is referenced on line 26. Subtitle on line 30, and photo on line 22. However, if these arguments are not passed from the individual page template, then our php logic sets default values. Default values for the title are spelled out beginning on line 5, subtitle beginning on line 8, and photo beginning on line 11.
<br>
<br>
One thing to point out is, beginning on line 11 there is the if statement for the photo argument. If there is not photo argument passed*, then it goes to the background image set in the post. However, if none was set then it will break the site, so we need a backup. The else part of this statement is the backup.
<br>
<br>
*One way to pass the photo argument is to enter the absolute URL of a photo on the internet like this (this is from page.php)...
<br>
<br>
<img width="500" alt="image" src="https://github.com/grandmarquis1986/Udemy-WordPress-Theme/assets/57111201/3f56f8a9-9f68-4d25-b73f-0e39e25d14b2">
<br>
<br>
This URL points to an image of the Union Pacific Big Boy locomotive.
<br>
<br>
<img width="800" alt="image" src="https://github.com/grandmarquis1986/Udemy-WordPress-Theme/assets/57111201/8b728939-2766-4681-af4e-be1625d16cec">