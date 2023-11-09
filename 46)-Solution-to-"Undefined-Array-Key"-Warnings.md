Copied directly from the course:
<br>
<br>

Hello everyone,
<br>
<br>
I want to explain how to fix the PHP warning messages that we're seeing on our website after we just created our pageBanner function. Before we look at the solution, let's first understand what the problem is.
<br>
<br>
Essentially, in older versions of PHP, while it wasn't a good idea to check the value of an array item that might not exist PHP would still let us do it. However, in modern versions of PHP you cannot try to access an array item that doesn't exist; if you do you will receive a warning message.
<br>
<br>
So, how can we safely write an IF statement where we want to do one thing if a variable is set, but do an entirely different thing if that variable isn't set? Simple, we can use a function in PHP called isset()
<br>
<br>
So, to fix our warnings we'd go into our theme's functions.php file and start adjusting our pageBanner function.
<br>
<br>
Instead of:
<br>
<img width="600" alt="image" src="https://github.com/grandmarquis1986/Udemy-WordPress-Theme/assets/57111201/a2e4b40b-a16d-4491-b6ca-44db847e0565">
<br>
We'd now have:
<br>
<img width="600" alt="image" src="https://github.com/grandmarquis1986/Udemy-WordPress-Theme/assets/57111201/94c6229c-0ded-4a34-b740-60851fd8076a">
<br>
<br>
The difference is that we're not directly trying to access an array item if it doesn't exist, we're using the specifically designed isset tool in PHP to check if it exists or not. This will fix our warning issue.
<br>
<br>
Instead of:
<br>
<img width="600" alt="image" src="https://github.com/grandmarquis1986/Udemy-WordPress-Theme/assets/57111201/842f1c62-8150-41c9-844c-bdc88b6dadc2">
<br>
We'd now have:
<br>
<img width="600" alt="image" src="https://github.com/grandmarquis1986/Udemy-WordPress-Theme/assets/57111201/1c11f8c9-1e83-43f5-a067-fd407b9fedbf">
<br>
Instead of:
<br>
<img width="600" alt="image" src="https://github.com/grandmarquis1986/Udemy-WordPress-Theme/assets/57111201/a4ccec6e-a70a-44b3-af3e-0dc00ce4bba3">
<br>
We'd now have:
<br>
<img width="600" alt="image" src="https://github.com/grandmarquis1986/Udemy-WordPress-Theme/assets/57111201/04864cae-aa38-49b5-a19d-6420bd390832">
<br>
This is a very common issue you'll run into on a variety of PHP projects and it's great to be able to identify the problem and know how to implement the fix.
<br>
<br>
Thanks!
Brad