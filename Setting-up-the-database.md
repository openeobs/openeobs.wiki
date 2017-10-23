# Provide Odoo with database connection information
There is a configuration file for Odoo usually found at `/etc/odoo/server.cfg`. In there you can specify information for connecting to the database by populating the `db_host`, `db_password`, and `db_user` fields as a minimum. There are other database related fields that will take default values if left untouched.

# Configure PostgreSQL to listen for remote connections
If PostgreSQL is running on a separate host to the Odoo server then it needs to be [configured to listen for remote connections](http://www.thegeekstuff.com/2014/02/enable-remote-postgresql-connection).