## Enhancements that could be added

* [Sites] Support for Wordpress Multi Site install.
  * Haven't explored this yet - maybe it already works.
* [Backups] Create a tar with `wp-content/uploads` folder and the database export file.
* [Backups] Document how to restore these backups manually.
* [Backups] Provide playbook to restore the backups.
* [Server] Use `monit` instead of systemd to monitor server health and restart processes when required.
* [Server] Configure email alerts with monit.
