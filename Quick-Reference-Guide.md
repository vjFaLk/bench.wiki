### General Usage
* `bench --help` - Show all commands and help
* `bench [command] --help` - Show help for command
* `bench --site [site-name]` - Add `--site` where applies to specify site for command
* `bench update` - Pulls changes for bench-repo and all apps, applies patches, builds JS and CSS, and then migrates.
  * `--pull`                Pull changes in all the apps in bench
  * `--patch`               Run migrations for all sites in the bench
  * `--build`               Build JS and CSS artifacts for the bench
  * `--bench`               Update bench
  * `--requirements`        Update requirements
  * `--restart-supervisor`  restart supervisor processes after update
  * `--auto`
  * `--upgrade`
  * `--no-backup`			  Don't take a backup before update
  * `--force`

###Setup
* `bench init [path]` - create sites, app, folder, get-app frappe, setup-auto-update, setup-backups

###Config
* `bench setup nginx` - sRegenrate nginx config
* `bench setup-auto-update off` - check periodically for updates
* `bench setup-backups off`

###Development
* `bench new-app [appname]` Creates a new app 
* `bench get-app [app-name] [repo-link]` - Downloads an app from an online repo and installs it
* `bench install-app`
* `bench new-site [sitename]` - Creates a new site
  * `--db-name TEXT`                Database name
  * `--mariadb-root-username TEXT`  Root username for MariaDB
  * `--mariadb-root-password TEXT`  Root password for MariaDB
  * `--admin-password TEXT`         Administrator password for new site
  * `--verbose`                     Verbose
  * `--force`                       Force restore if site/database already exists
  * `--source_sql TEXT`             Initiate database with a SQL file
  * `--install-app TEXT`            Install app after installation`
* `bench use [site]` Sets a default site
* `bench drop-site` - Removes site from disk and database completely
  *`--root-login TEXT` 
  *`--root-password TEXT`
* `bench console` - Opens a IPython console in the bench venv
* `bench execute` - Execute a method inside any app.
  * Eg : `bench execute frappe.utils.scheduler.enqueue_scheduler_events`
* `bench mysql` - Opens SQL Console 


###Scheduler 
* `bench enable-scheduler` - Enables Scheduler that will run scheduled tasks
* `bench doctor` - Get diagnostic info about background workers 
* `bench show-pending-jobs`- Get pending jobs
* `bench purge-jobs` - Destroy all pending jobs