# Maintenance mode

Realized through the [Nginx configuration](https://github.com/eawag-rdm/eaw-ckan-tools/blob/master/ckan_default). Depending on existence of the file [`/etc/nginx/sites-available/maintenance.html`](https://github.com/eawag-rdm/eaw-ckan-tools/blob/master/maintenance.html), the server will return status code 503 with `maintenance.html`.