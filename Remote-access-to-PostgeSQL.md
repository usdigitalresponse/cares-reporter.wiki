### Knex

Use knex migrate to create and edit tables in the database, use knex seed to add values to tables in the database.

### psql

Install psql on your local system, then you can connect a psql command line session to your Render.com database using the "PSQL command" invocation string found in the database/info tab in your Render.com admin interface:

![PSQL command string](https://user-images.githubusercontent.com/2043732/111940803-a05ed480-8a9d-11eb-8ca3-0163391a19e7.png)

### pg_dump

Install pg_dump on your local system, then you can use it to dump the remote database into your local system using the "External Connection String" from the Render.com database admin user interface (see illustration above). Note that when you paste this string into your command line, you need to add ?ssl=true at the end of it, so your command will look like this:

  $ pg_dump <External Connection String>?ssl=true > dumpfilename.sql
