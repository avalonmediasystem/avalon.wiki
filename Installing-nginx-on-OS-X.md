To install nginx for OS X:

1.  [Install the homebrew](http://brew.sh/) package manager if needed.
1.  If homebrew was previously installed:
  1. Update homebrew: `brew update`
  1. Uninstall any old stale versions of nginx: `brew uninstall nginx`
1.  Install libav: `brew install libav`
1.  Install nginx and associated modules: `brew install nginx-full --with-vod-module --with-rtmp-module --with-auth-req`
1.  Once this complete the console will print information about your install.  Review the location of the .conf file and the commands to start and stop nginx.  
  `Docroot is: /usr/local/var/www

The default port has been set in /usr/local/etc/nginx/nginx.conf to 8080 so that
nginx can run without sudo.

nginx will load all files in /usr/local/etc/nginx/servers/.

- Tips -
Run port 80:
 $ sudo chown root:wheel /usr/local/Cellar/nginx-full/1.10.1/bin/nginx
 $ sudo chmod u+s /usr/local/Cellar/nginx-full/1.10.1/bin/nginx
Reload config:
 $ nginx -s reload
Reopen Logfile:
 $ nginx -s reopen
Stop process:
 $ nginx -s stop
Waiting on exit process
 $ nginx -s quit
`