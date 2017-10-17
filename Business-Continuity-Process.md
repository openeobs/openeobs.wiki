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
1. In Settings -> General Settings there will now be an input with a label of 'wards to backup'. This is a tag box so search for the wards you want backed up, add them and press save.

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

# Setting up sync to network drive
### Ensure cifs-utils is installed
The BCP script requires **cif-utils** to be installed.
```bash
yum install cifs-utils
```
You can check if cif is installed by ensuring `/sbin/mount.cif` is present.

### Create variables file
1. Log in as Root
1. Start a new TMUX session
1. Navigate to `nh_configurations/nh_deployment`.
nh_configurations could be located anywhere on the system, but often it is at `/opt/nh/nh_configurations`.
1. View the bash script usage for information on how to create a variables file by running the command without any arguments.

```bash
./source/bcp_rsync.sh
```

5. At this point you can run the bash script manually to do a run of the BCP or you can set up a CRON job.

### Setup the CRON job
1. A crontab is setup with the following so it runs at XX:30 every hour:

```
30 * * * * /path/to/bcp_rsync.sh -l /path/to/variables_file.sh > /var/log/bcp_rsync.log 2>&1
```

2. `/var/log/bcp_rsync.log` will hold the output of the bcp_rsync command but this is overridden by every run of the command (verified by using `ls -talh` on the file to show when last modified).
3. `/var/log/cron` will hold the output of the cron being run.