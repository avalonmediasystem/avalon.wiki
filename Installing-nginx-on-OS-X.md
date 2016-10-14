To install nginx for OS X:

1.  [Install the homebrew](http://brew.sh/) package manager if needed.
1.  If homebrew was previously installed:
  1. Update homebrew: `brew update`
  1. Uninstall any old stale versions of nginx: `brew uninstall nginx`
1.  Tap the home brew nginx repository: `brew tap nginx`
1.  Install nginx and associated modules: `brew install nginx-full --with-vod-module --with-rtmp-module --with-auth-reqmodule --with-http_sub_module`
1.  Once this complete the console will print information about your install.  Review the location of the .conf file and the commands to start and stop nginx.  For streaming you'll need to start nginx in addition to the rails app for dev testing.
1.  Copy the [example conf](https://github.com/avalonmediasystem/config-files/blob/master/nginx/nginx.conf.example) to your local nginx.conf
  1. Change out the /PATH/TO/STREAMFILES/ entries to your steamfile 
  1. Change `AVALON_BASE_URL` to your local host URL (probably 127.0.0.1:3000)
  1. Change ports if needed
  1. Update your `avalon.yml` to point to the ports set in your `nginx.conf`
1. Start nginx: `nginx`
 