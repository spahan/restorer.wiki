Restorer is intended to be a simple user friendly backup tool for btrfs-volumes.

It is inspired by the simplicity of timemachine by apple.

For now this page collects ideas/concepts/infos on how to do this.



* Make incremental backups often (eg, every 5 mins?)
* use btrfs-send/btrfs-receive with snapshots (allows to pipe trough ssh for advanced users)
* simple config tool running in usersland (dbus?)
  * list all btrfs-volumes on the local system
  * if no backup volume is specified, send notification on new volumes added (if btrfs or if new volume is not initialized)
  * add /home and all other btrfs-volumes below automatically
* if backup target/disk is not available shall we keep local snaphots to sync later?
* Retention should be automaticaly based on disk usage, not retention period.
* Howto retention?
  * keep 5 mins till 1 hour, then keep hourly. how many hourly and what then? 6 hour intervall? depending on disk size and kept days/week/months what do we keep if disk gets full? shall user be able to configure? what algorithm to use?
 