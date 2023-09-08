This lesson focused on the front-page.php file, and we adjusted the $homePageEvents query. 

By adding the parament 'orderby' => 'meta_value' you can query based on the meta data in posts. When querying by meta data you will also need to include the parameter 'meta_key' to let it know which specific meta data to look at.

<img width="800" alt="image" src="https://github.com/grandmarquis1986/Udemy-WordPress-Theme/assets/57111201/bfd3daf1-e13c-44d8-9280-7e3503831d5a">

The 'meta_query' line lets you query meta data and it is set equal to an array. You give it an array because it can check for multiple parameters. You should use a new array for each parameter you are checking. In this case, we are only checking for event dates that are NOT in the past.

'orderby' => 'rand' will sort by random order
'post_per_page' => -1 will return all the posts that meet the specified criteria
'orderby' => 'meta_value'
If you are going to sort by meta_value, you will also need to add the parameter 'meta_key'
"meta" is all the additional data associated with a post