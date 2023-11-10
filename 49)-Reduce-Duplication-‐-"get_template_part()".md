get_template_part() is a function that lets you create a template in one place that you can use throughout your website.
<br>
<br>
<img width="500" alt="image" src="https://github.com/grandmarquis1986/Udemy-WordPress-Theme/assets/57111201/2ccc7a5b-b53f-4234-a4a0-c1e1d3eb06a3">
<br>
<br>
The function get_template_part(x,y) can take two arguments. The first (x) is simply the slug of where this template part exists. The second argument looks wherever the slug points-y. One are this can be particularly useful is if you replace the second argument with a function such as get_post_type(). 
<br>
<br>
<img width="500" alt="image" src="https://github.com/grandmarquis1986/Udemy-WordPress-Theme/assets/57111201/975b84e8-e16b-4c0f-8d43-3243f54e045a">
<br>
<br>
With the example above you can see how you can point to a specific file, but then the function in the second argument will return professor, event, program, etc. In the directory template-parts you can have files called content-event, content-professor, content-program, etc. Now you function is setup to dynamically pull the necessary template part; thus less code and more flexible.
<br>
<br>
So how do you know whether you should use a recyclable function to reduce duplicate code or create a template part? Which tool is right for the job? Here is one way to think about it:
<br>
<br>
If I want the duplicate code in question to be flexible. If I want to be able to pass it arguments to do different things (like we did in with pageBanner(); from lessons 45-48), that is a good time to create a recyclable function that lives in fucntions.php.
<br>
<br>
On the other hand, if I have a blob of code that is always going to be the same (no custom arguments and / or parameters), that may be a good time to use template parts.