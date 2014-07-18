##Cloning a Database on a Single Machine

    CREATE DATABASE new_clone WITH TEMPLATE old_database;

That should clone the database, might want to do a backup first to make sure.  That has to be done from the postgres command line.  And then to copy the pictures and what not over, just do

    cp -R /path/to/source /path/to/destination

If that database clone doesn't work, could try [this more verbose version](http://alexharvey.eu/database/postgresql/quickly-copy-a-postgresq-database/):

    $ sudo -u postgres pg_dump -Fc coolProject > coolProject.dump
    $ sudo -u postgres psql
    
    psql (8.4.8)
    Type "help" for help.
    postgres=# create database coolProjectClone;
    postgres=# q
    
    $ sudo -u postgres pg_restore -d coolProjectClone coolProject.dump

If you get errors about active users, according to [this link](http://stackoverflow.com/questions/876522/creating-a-copy-of-a-database-in-postgres) you can kill them with this command.

    /* KILL ALL EXISTING CONNECTION FROM ORIGINAL DB (sourcedb)*/
    SELECT pg_terminate_backend(pg_stat_activity.procpid) FROM pg_stat_activity 
    WHERE pg_stat_activity.datname = 'SOURCE_DB' AND procpid <> pg_backend_pid();
    
    /* CLONE DATABASE TO NEW ONE(TARGET_DB) */
    CREATE DATABASE TARGET_DB WITH TEMPLATE SOURCE_DB OWNER USER_DB;


**Remember** to change SOURCE_DB to the db that you're copying.  