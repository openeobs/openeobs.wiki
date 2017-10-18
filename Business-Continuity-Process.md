Open-eObs replaces traditional paper-based systems but it is important that businesses are able to continue running in the event that they no longer have access to their IT systems.

# Process
In LiveObs there is a module called nh_eobs_backup. This module has a cron job that prints PDF reports for spells that meet these conditions:
- The spell is within the locations set via the server configuration.
- The spell has an observation that hasn't been printed (a flag on the spell is used to handle this)
The printed reports are then put into `/bcp/out`.

Another cron job runs the `bcp_rsync` bash script which then takes the files in `/bcp/out` and puts them into a shared drive which is provided by the Client. The client's staff can then see the files in their shared drive.

# Setting up BCP
### Check backup module is installed
1. Log in to Open-eObs as a System Admin.
1. In Settings -> Local Modules find nh_eobs_backup and install this module.
1. In Settings -> General Settings there will now be an input with a label of _Locations to print backup observation reports for_. This is a tag box so search for the wards you want backed up, add them and press save.

### Ensure the BCP output directory is created
When the server is provisioned the `/bcp/out` directory should be created, if this isn't created then the script will error saying directory not found. If the directory does not exist you can create it.

```bash
sudo mkdir -p /bcp/out
```

You will also need to ensure the directory has write permissions for the **odoo** user.

```bash
sudo chown -R odoo /bcp # -R makes the command recursive
sudo chmod -R u+rwx /bcp
```

### Configure the CRON Job
Modify `openeobs/nh_eobs_backup/data/cron.xml` to change the frequency of the CRON job and other parameters. You will probably need to restart the application passing `-u nh_eobs_backup` for the changes to take effect.

# Enhanced BCP
For more robust Business Continuity the reports can then be synced to remote drives for extra redundancy. This is one of the services that the [LiveObs](http://www.liveobs.com/) managed service solution offers.