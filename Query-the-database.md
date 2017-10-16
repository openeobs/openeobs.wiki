1. Gain SSH access to the database server.
1. Run the commands below.
```bash
sudo -u postgres psql  # Start PSQL as the postgres user (only the postgres user can run this command).
# Now you can enter SQL queries directly into the prompt, but let's check out some useful commands.
\l  # List available databases (A single Postgres instance can house many databases).
nhclinical >>> \c nhclinical  # Connect to the nhclinical database.
\d  # List all tables.
```