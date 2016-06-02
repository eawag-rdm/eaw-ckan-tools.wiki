# Maintenance mode

Realized through the Nginx configuration, [**/etc/nginx/sites-available/chan_default**](https://github.com/eawag-rdm/eaw-ckan-tools/blob/master/ckan_default). Depending on existence of the file [**/etc/nginx/sites-available/maintenance.html**](https://github.com/eawag-rdm/eaw-ckan-tools/blob/master/maintenance.html), the server will return status code 503 with `maintenance.html`. The Nginx configuration contins a clause that will retain access for one specific remote address (developer-machine).

It appears that `maintenance.html` can not contain links. Instead all content has to be inlined (else redirection gets out of hand somehow).

The script [**ck-maintain**](https://github.com/eawag-rdm/eaw-ckan-tools/blob/master/ck-maintain) switches maintenance mode on and off.

# Database backup

We run [**ck-bak-db**](https://github.com/eawag-rdm/eaw-ckan-tools/blob/master/ck-bak-db) as a 3-hourly cron-job.

    # dumps the ckan database
    MAILTO=admin1@eawag.ch,admin2@eawag.ch
    0 */3 * * * root /home/ckan/bin/ck-bak-db |/usr/bin/logger

The database is dumped using pg_dump to a [specific location](https://github.com/eawag-rdm/eaw-ckan-tools/blob/master/ck-bak-db#L17-L18), currently on the same server (should go elsewhere).

A reverse incrementlal backup is realized by using [rdiff-backup](http://www.nongnu.org/rdiff-backup/) on a directory that contains the dumpfile.

Errors (output to `stderr`) trigger emails to the admins (standard behaviour) and normal operation is logged to `/var/log/user.log` through `logger`.

# Synchronization

[**ck-sync**](https://github.com/eawag-rdm/eaw-ckan-tools/blob/master/ck-sync) is being used from the development-machine to synchronize the database as well as the resources from the production-server to the local machine.