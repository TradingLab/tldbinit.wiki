# PostgreSQL Setup

Determine the system directory to put the databases, reserve enough memory to store all your tables, indexes, and others.

e.g. the directory in another hard disk could be:

/var/run/media/jordi/aeb69ef0-aa4d-4545-8cd4-8f6aa18f302f/jordi/data

## Installation

Open a terminal and execute the command:

$ sudo apt-get install postgresql

This command will install the packages needed for a database management system complete data, which inlcudes the postgres server, the client psql command line and other important tools that will be described later. 

Create the database "mydb"

$ createdb mydb


# PostgreSQL commands

Enter the PostgreSQL line command for manual maintenance.

$ psql mydb

Then you can enter commands, to obtain a complete list of online commands enter \?.

mydb=# \?

# PostgreSQL tools

The PostgreSQL administrator:

$ pgadmin3

The PostgreSQL Access, an interface for the database management:

$ pgaccess

# References

http://www.tutorialspoint.com/postgresql/postgresql_c_cpp.htm 



