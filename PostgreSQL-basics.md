# PostgreSQL Setup

Determine the data directory, or data area to put the database cluster, reserve enough memory to store all your tables, indexes, and others. The default directory is /usr/local/pgsql/data

e.g. the directory in another hard disk could be:

/var/run/media/jordi/aeb69ef0-aa4d-4545-8cd4-8f6aa18f302f/jordi/data

## Installation

Open a terminal and execute the following commands:

$ sudo apt-get install postgresql

This command will install the packages needed for a database management system complete data, which inlcudes the postgres server, the client psql command line and other important tools that will be described later. 

### initdb -- create a new PostgreSQL database cluster 
$ initdb mydb 
### dropdb -- Erase a new PostgreSQL database cluster
$ dropdb mydb 


Initialize the determine the database cluster:

$ dbinit -D /var/run/media/jordi/aeb69ef0-aa4d-4545-8cd4-8f6aa18f302f/jordi/data

"ATENCION: activando autentificación «trust» para conexiones locales.
Puede cambiar esto editando pg_hba.conf o usando el parámetro -A,
o --auth-local y --auth-host la próxima vez que ejecute initdb."

Now you can start the database server with these commands:

$ postgres-D /var/run/media/jordi/aeb69ef0-aa4d-4545-8cd4-8f6aa18f302f/jordi/data

or

pg_ctl -D /var/run/media/jordi/aeb69ef0-aa4d-4545-8cd4-8f6aa18f302f/jordi/data -l reg_file start

Create the database "mydb"

$ createdb mydb

To delete this database execute:

$ dropdb mydb

## Starting the Database Server

$ postgres -D /usr/local/pgsql/data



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

http://www.postgresql.org/docs/9.1/static/creating-cluster.html

http://pgsqltutorial.readthedocs.org/es/latest/part_i/installation.html

http://www.tutorialspoint.com/postgresql/postgresql_c_cpp.htm 



