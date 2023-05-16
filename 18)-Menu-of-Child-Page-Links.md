This lesson focuses on the creation of a menu that only appears when there are children pages.

<img width="400" alt="image" src="https://github.com/grandmarquis1986/Udemy-WordPress-Theme/assets/57111201/fdeff054-d90d-46c4-8bd0-abe9f8198d07">

To get this menu to only appear on pages that had children pages, the following code was used: 

<img width="1100" alt="image" src="https://github.com/grandmarquis1986/Udemy-WordPress-Theme/assets/57111201/205a4e9a-1034-4127-8f9c-1a9894ee8f72">


wp_list_pages() creates links to every, single page on the website. You can pass this function an argument of an associative array.

'sort_column' 