In the Event: Science of Cats, we related it to the Biology program. This lesson explains how to display that relations on the front end of the website.

<strong>IMPORTANT NOTE:</strong> print_r(); will print all sorts of information about whatever argument is passed. For example:
<br>
<br>
<img width="800" alt="image" src="https://github.com/grandmarquis1986/Udemy-WordPress-Theme/assets/57111201/8b2514f4-4a64-4ed7-a2c4-2d81293e72ff">
<br>
<br>
Yields:
<br>
<br>
<img width="1000" alt="image" src="https://github.com/grandmarquis1986/Udemy-WordPress-Theme/assets/57111201/e7fbd074-c21b-458d-98c5-308027bb45e6">
<br>
<br>
Now, to display the related Programs on the Event page we added the following code:
<br>
<br>
<img width="1000" alt="image" src="https://github.com/grandmarquis1986/Udemy-WordPress-Theme/assets/57111201/6f68a08d-45f0-4df6-be92-68b5cce2a89d">
<br>
<br>
The next part is a bit trickier. Now we need to display related events on the Programs page. The database has this information, so we will need to write a custom query. The Upcoming Events section of front-page.php is a good starting point, so we copied and pasted that code.
<br>
<br>
<img width="800" alt="image" src="https://github.com/grandmarquis1986/Udemy-WordPress-Theme/assets/57111201/3f7dacec-7318-4aeb-9dd2-4e5ee2031346">
<br>
<br>
Basically, inside the array (line 51), after the first array (line 52), we created a new array (line 59) to check more conditions. Here we are looking to see if the array of related programs contains the ID # of the program post.
<br>
<br>
The reason line 62 is concatenating " on the front and back of the get_the_ID() is because of the way WordPress stores the data. WordPress doesn't store a true array in the database. Instead it stores the data in a serialized format, and it wraps each value in quotations. This method of searching the serialized array ensures you don't wind up with any false positives.
<br>
<br>
For example, if you had array of (12,120,812,1250) it would be stored in the database as a:4:{i:0;i:12;i:1;i:120;i:2;i:812;i:3;i:1250;} with quotations around each value.
<br>
<br>
<img width="400" alt="image" src="https://github.com/grandmarquis1986/Udemy-WordPress-Theme/assets/57111201/a5cdd5c5-d402-4f5a-986d-48700b31153f">
<br>
<br>
Now we can see the relationship an event has to a program(s):
<br>
<br>
<img width="800" alt="image" src="https://github.com/grandmarquis1986/Udemy-WordPress-Theme/assets/57111201/d9958fc4-37d6-4946-8d18-da3825dee7fa">
<br>
<br>
And we can also see the relationship programs have to events:
<br>
<br>
<img width="800" alt="image" src="https://github.com/grandmarquis1986/Udemy-WordPress-Theme/assets/57111201/d010b6e2-23a0-4086-8eee-a593f2dd4a88">



