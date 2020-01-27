Super Intuitive can be installed just like any LAMP stack website. 

The short version: Unzip super intuitive into your Apache public directory, usually /var/www/html.
Go to the site that points there, usually localhost and follow the simple steps. A GRANT ALL user is needed for setup, but the SI installer will create its own user/pw and database. The superusers password is not stored anywhere.  

Super Intuitive is a "One Page" application that not only handles different pages from one index file, but it handles different domains and sub-domains from the same index file. There is no need for virtual hosts.
Of course you can still use virtual hosts but they are not required.   