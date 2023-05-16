This lesson is just a follow along and make updates lesson. It doesn't really teach anything. Updates are to the header.php file. The following additions to the code are made:

<img width="400" alt="image" src="https://github.com/grandmarquis1986/Udemy-WordPress-Theme/assets/57111201/b786a7a5-cd5e-4a14-b955-4ad25b9702d3">

<meta name="viewport" content="width=device-width, initial-scale=1">
<html <?php language_attributes(); ?> >
<meta charset="<?php bloginfo('charset'); ?>">
<body <?php body_class(); ?>>

This is how those additions appear in the text editor:

<img width="500" alt="image" src="https://github.com/grandmarquis1986/Udemy-WordPress-Theme/assets/57111201/2c1dfbcb-fbbb-43e5-9ec4-95c9375f369a">

When the pages is inspected in Google Chrome, this is the result:

<img width="500" alt="image" src="https://github.com/grandmarquis1986/Udemy-WordPress-Theme/assets/57111201/bbfadfed-096e-4f71-b5f3-df823a182918">

<img width="800" alt="image" src="https://github.com/grandmarquis1986/Udemy-WordPress-Theme/assets/57111201/0dbbec0f-d4a6-4120-9533-000b32a534ff">

The body_class(); function outputs a lot of information that can be used in CSS or JavaScript.

