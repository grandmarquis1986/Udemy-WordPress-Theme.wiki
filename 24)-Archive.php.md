This lesson focuses on the Archive function of WordPress which looks at blog posts by only a certain category, date, author, etc. By default, index.php handles how archives are displayed. However, it is a fallback, and WordPress would prefer to us Archive.php.

One way to setup custom greetings depending on the type of archive is with an 'if' statement as follows:

<img width="800" alt="image" src="https://github.com/grandmarquis1986/Udemy-WordPress-Theme/assets/57111201/385c5826-9ca1-4717-87c7-87376c9d072d">

the_archive_title(); will produce results like this: 

<img width="424" alt="image" src="https://github.com/grandmarquis1986/Udemy-WordPress-Theme/assets/57111201/75d96c16-f58c-48d9-9d3e-ceb9f5acaef8">
<img width="424" alt="image" src="https://github.com/grandmarquis1986/Udemy-WordPress-Theme/assets/57111201/c167f757-bec2-46ff-96eb-19eb9b45a3cb">

the_archive_description(); pulls information from different areas depending on the type of archive:
For Authors the information comes from Users > Profile > Biographical Info
For Categories the information comes from Posts > Categories > pick the specific tpye > Description


