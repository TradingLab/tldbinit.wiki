# PostgreSQL Setup

Determine the data directory, or data area to put the database cluster, reserve enough memory to store all your tables, indexes, and others. The default directory is /usr/local/pgsql/data

e.g. the directory in another hard disk could be:

/var/run/media/jordi/aeb69ef0-aa4d-4545-8cd4-8f6aa18f302f/jordi/data

## Installation

Open a terminal and execute the following commands:

    $ sudo apt-get install postgresql

This command will install the packages needed for a database management system complete data, which inlcudes the postgres server, the client psql command line and other important tools that will be described later. 

### initdb -- create a new PostgreSQL database cluster 

Initialize the disk area for database cluster:

    $ initdb -D /var/run/media/jordi/aeb69ef0-aa4d-4545-8cd4-8f6aa18f302f/jordi/data

The messages generated

    Los archivos de este cluster serán de propiedad del usuario «jordi».
    Este usuario también debe ser quien ejecute el proceso servidor.
    El cluster será inicializado con configuración regional «es_ES.UTF-8».
    La codificación por omisión ha sido por lo tanto definida a «UTF8».
    La configuración de búsqueda en texto ha sido definida a «spanish».
    
    corrigiendo permisos en el directorio existente /var/run/media/jordi/aeb69ef0-   aa4d-4545-8cd4-8f6aa18f302f/jordi/data ... hecho
    creando subdirectorios ... hecho
    seleccionando el valor para max_connections ... 100
    seleccionando el valor para shared_buffers ... 32MB
    creando archivos de configuración ... hecho
    creando base de datos template1 en /var/run/media/jordi/aeb69ef0-aa4d-4545-8cd4-8f6aa18f302f/jordi/data/base/1 ... hecho
    inicializando pg_authid ... hecho
    inicializando dependencias ... hecho
    creando las vistas de sistema ... hecho
    cargando las descripciones de los objetos del sistema ... hecho
    creando algoritmos de ordenamiento ... hecho
    creando conversiones ... hecho
    creando diccionarios ... hecho
    estableciendo privilegios en objetos predefinidos ... hecho
    creando el esquema de información ... hecho
    instalando el lenguaje PL/pgSQL ... hecho
    haciendo vacuum a la base de datos template1 ... hecho
    copiando template1 a template0 ... hecho
    copiando template1 a postgres ... hecho
    
    ATENCIÓN: activando autentificación «trust» para conexiones locales.
    Puede cambiar esto editando pg_hba.conf o usando el parámetro -A,
    o --auth-local y --auth-host la próxima vez que ejecute initdb.
    
    Completado. Puede iniciar el servidor de bases de datos usando:
    
    postgres -D /var/run/media/jordi/aeb69ef0-aa4d-4545-8cd4-8f6aa18f302f/jordi/data
    o
    pg_ctl -D /var/run/media/jordi/aeb69ef0-aa4d-4545-8cd4-8f6aa18f302f/jordi/data -l archivo_de_registro start


Now you can start the database server with these commands:

    $ postgres-D /var/run/media/jordi/aeb69ef0-aa4d-4545-8cd4-8f6aa18f302f/jordi/data

or

    pg_ctl -D /var/run/media/jordi/aeb69ef0-aa4d-4545-8cd4-8f6aa18f302f/jordi/data -l reg_file start

Now create the database cluster "tldb"

    $ initdb tldb

Some messages appears:

    Los archivos de este cluster serán de propiedad del usuario «jordi».
    Este usuario también debe ser quien ejecute el proceso servidor.
    El cluster será inicializado con configuración regional «es_ES.UTF-8».
    La codificación por omisión ha sido por lo tanto definida a «UTF8».
    La configuración de búsqueda en texto ha sido definida a «spanish».
    
    creando el directorio tldb ... hecho
    creando subdirectorios ... hecho
    seleccionando el valor para max_connections ... 100
    seleccionando el valor para shared_buffers ... 32MB
    creando archivos de configuración ... hecho
    creando base de datos template1 en tldb/base/1 ... hecho
    inicializando pg_authid ... hecho
    inicializando dependencias ... hecho
    creando las vistas de sistema ... hecho
    cargando las descripciones de los objetos del sistema ... hecho
    creando algoritmos de ordenamiento ... hecho
    creando conversiones ... hecho
    creando diccionarios ... hecho
    estableciendo privilegios en objetos predefinidos ... hecho
    creando el esquema de información ... hecho
    instalando el lenguaje PL/pgSQL ... hecho
    haciendo vacuum a la base de datos template1 ... hecho
    copiando template1 a template0 ... hecho
    copiando template1 a postgres ... hecho
    
    ATENCIÓN: activando autentificación «trust» para conexiones locales.
    Puede cambiar esto editando pg_hba.conf o usando el parámetro -A,
    o --auth-local y --auth-host la próxima vez que ejecute initdb.
    
    Completado. Puede iniciar el servidor de bases de datos usando:
    
    postgres -D tldb
    o
    pg_ctl -D tldb -l archivo_de_registro start

## dropdb -- erase database cluster

    $ dropdb tldb

## Starting the Database Server


    $ postgres -D tldb

or

    $ postgres -D /var/run/media/jordi/aeb69ef0-aa4d-4545-8cd4-8f6aa18f302f/jordi/data

## createdb

Finally create your database tldb

    $ createdb tldb

### dropdb -- Erase a new PostgreSQL database cluster

To delete this database execute:

    $ dropdb tldb


# Running the database

Once create the database tldb then enter the PostgreSQL line command for manual maintenance.

    $ psql tldb

Then you can enter commands, to obtain a complete list of online commands enter \?.

    tldb=# \?

# PostgreSQL tools

The PostgreSQL administrator:

    $ pgadmin3

The PostgreSQL Access, an interface for the database management:

    $ pgaccess

# References

http://www.postgresql.org/docs/9.1/static/creating-cluster.html

http://pgsqltutorial.readthedocs.org/es/latest/part_i/installation.html

http://www.tutorialspoint.com/postgresql/postgresql_c_cpp.htm 



