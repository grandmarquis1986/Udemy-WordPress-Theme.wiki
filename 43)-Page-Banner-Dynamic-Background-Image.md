In this lesson we learn how to give pages a custom background image. From the Admin area we create a Custom Field that allows users to upload a photo for a custom background image.
<br>
<br>
<img width="728" alt="image" src="https://github.com/grandmarquis1986/Udemy-WordPress-Theme/assets/57111201/99d9c121-205f-43fd-ad31-ed2ba3d0235e">
<br>
<br>
It is a bit unintuitive, put by saying to add a custom background if it is or it is not a Post type, you've covered all your bases. This way there will always be the option to have the custom background image.
<br>
<br>
Now we go to the single-professor.php file and update the code (line 17) to pull in the subtitle:
<br>
<br>
<img width="800" alt="image" src="https://github.com/grandmarquis1986/Udemy-WordPress-Theme/assets/57111201/a7db4271-3730-4f2b-a7a4-ed8c0e446ff6">
<br>
<br>
<img width="800" alt="image" src="https://github.com/grandmarquis1986/Udemy-WordPress-Theme/assets/57111201/2aee6491-357d-48c7-bef4-70b34a54b623">
<br>
<br>
Now, to add in the custom background image we are going delete the highlight PHP from line 10:
<br>
<br>
<img width="800" alt="image" src="https://github.com/grandmarquis1986/Udemy-WordPress-Theme/assets/57111201/8db101de-2182-4e9c-a7a1-ff5be4ff5956">
<br>
<br>
And change it to this:
<br>
<br>
<img width="800" alt="image" src="https://github.com/grandmarquis1986/Udemy-WordPress-Theme/assets/57111201/6da9e449-76dd-4c91-8e16-8abff52dc9aa">
<br>
<br>
An important point here is to understand what kind of information comes back when you create a variable. Well, in WordPress, when a variable is created it will return an array. To find out what information comes back from an array, a simple method is just to print it to the screen so you can see it. You can do that with code like this (see line 13):
<br>
<br>
<img width="500" alt="image" src="https://github.com/grandmarquis1986/Udemy-WordPress-Theme/assets/57111201/9962db2b-74d4-4a90-9c64-9ac3b56e5e2a">
<br>
<br>
This code will return the following data about the variable:
<br>
<br>
<img width="800" alt="image" src="https://github.com/grandmarquis1986/Udemy-WordPress-Theme/assets/57111201/15091960-090d-476a-acd5-8483094bab64">
<br>
<br>
From here we will update the photo being used by adjusting the code. Instead of looking into the variable's array and just going to the URL (of the image), we are going to go to the specific [size] property of the array (which is another array) and go to the [pageBanner] property. 
<br>
<br>
<img width="800" alt="image" src="https://github.com/grandmarquis1986/Udemy-WordPress-Theme/assets/57111201/be74defd-3d6e-4d97-b98a-652469d7a758">
<br>
<br>
<img width="800" alt="image" src="https://github.com/grandmarquis1986/Udemy-WordPress-Theme/assets/57111201/2a43a25f-ff62-4221-b7ba-d62eb9948c01">
<br>
<br>
If you wanted even more, fine-grain control over how the image is displayed, from the Admin section you can the Professor's page and edit the image. Click on "Crop Image" and be sure to select the tab of the image size you are wanting to edit.
<br>
<br>
<img width="400" alt="image" src="https://github.com/grandmarquis1986/Udemy-WordPress-Theme/assets/57111201/f0c72d8f-6295-4796-9677-07d8228e1fe2">
<br>
<br>
<img width="400" alt="image" src="https://github.com/grandmarquis1986/Udemy-WordPress-Theme/assets/57111201/d406d7d2-e369-4236-ab65-ad06b9b73e0e">
<br>
<br>
Now remember, to see the changes on the actual website you'll need to do a hard refresh (Shift + Refresh) in order to clear the cache.




