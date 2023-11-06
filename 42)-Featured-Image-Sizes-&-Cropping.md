If you want to use one of your custome image sizes, simply pass the name of the image size (given in functions.php) as an argument when calling the image (as in Line 27)
<br>
<br>
<img width="600" alt="image" src="https://github.com/grandmarquis1986/Udemy-WordPress-Theme/assets/57111201/a049c88a-23ea-47aa-9683-0938d8e113f8">
<br>
<br>
In fucntions.php, you set how you want images to be cropped when creating a custom image size. Rather than having the final condition be true (as seen in lines 20 & 21), you can provide an array: array('left/right/center','top/center/bottom');
<br>
<br>
<img width="600" alt="image" src="https://github.com/grandmarquis1986/Udemy-WordPress-Theme/assets/57111201/9e125815-4905-4b23-a9b6-d8031b0b2eb6">
<br>
<br>
However, if you want to use a custom crop for each image there is a good plugin for that:
<br>
<br>
<img width="600" alt="image" src="https://github.com/grandmarquis1986/Udemy-WordPress-Theme/assets/57111201/3aa21261-241e-454f-87e5-4353b6733abe">
<br>
<br>
Once this plugin is installed, when you are in the Admin section of WordPress and looking at images, you will notice a new feature to crop that specific image.
<br>
<br>
<img width="300" alt="image" src="https://github.com/grandmarquis1986/Udemy-WordPress-Theme/assets/57111201/79ed99b3-4959-401e-83a5-e6af6f16fa4d">
<br>
<br>
When you enter the Crop Image screen you will see the Thumbnail size along with any other customer sizes that you've created. Adjust the appropriate image as you see fit, and then save your changes.
<br>
<br>
<img width="600" alt="image" src="https://github.com/grandmarquis1986/Udemy-WordPress-Theme/assets/57111201/59a79635-4af7-48e4-bf60-a09f5aa9bebd">
<br>
<br>
Once you have made the changes, simply refreshing the browser won't make the changes appear. That is because the browser is still using the cached version of the photo. In Chrome, hold the Shift key while hitting the Refresh button. That will perform a "hard" reset, and you will see the new image.




