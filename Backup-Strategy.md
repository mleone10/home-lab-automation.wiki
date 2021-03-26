As is the case with EC2 instances, we should assume that the home lab and VMs might fail at any moment, resulting in data loss.  The ideal solution would involve multiple tiers of storage and backups, likely involving a NAS so as to centralize all data into one machine.  That NAS would then handle backups, snapshots, and offsite storage.

For now, however, a simple solution using S3 has been implemented.  A new AWS user has been created, and each VM has been configured with access.  Additionally, a common directory, `/backup` has been created in every VM's root directory. Every day, a `cron` job will zip the contents of `/backup` and copy the resultant archive to S3.

To account for data recovery, a series of Ansible scripts have also been created to attempt to download a given VM's backup from S3 if the backup does not already exist.  The full lifecycle, then, is:
* On VM creation, check for an existing backup in S3.
* If it exists, download and unarchive it
* If it does not, create a directory at `/backup`