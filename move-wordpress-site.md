```
1 - get source code
2 - export db .sql
3 - replace old domain to new domain ( remove https ) in .sql file 
4 - add line SET sql_mode = ''; to top of .sql file
5 - create new db and run query .sql file to new db
6 - upload code to new folder
7 - edit wp-config.php
8 - run new domain in browser
9 - access new-domain/wp-admin.php to save permanlink in setting
10 - done 
ref : https://www.wpexplorer.com/migrating-wordpress-website/
https://wordpress.org/support/article/moving-wordpress/
```