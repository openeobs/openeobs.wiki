To install LiveObs modules they must be present in Odoo's _addon directories_.

In Odoo's configuration file at `/etc/odoo/server.cfg` there is a field called `addons_path` which accepts a list of paths.

These paths are the _addon directories_ where you place custom Odoo modules. On server start Odoo will inspect these directories for modules and make them available to install via the admin console (or via the command line).
