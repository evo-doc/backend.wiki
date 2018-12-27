Setting up server is quite simple. You'll need sqlite3 or postgresql database, also you'll it is recommended to use web server as proxy.
For user configuration use environment variable `EVODOC_CONFIG_FILE`, this specifies where user configuration is located. Use full path just to be sure. Configuration format is classic `.cfg` file for Flask (ie. FLASK_ENV=...).


For building document you'll need pandoc and texlive installed on the server.