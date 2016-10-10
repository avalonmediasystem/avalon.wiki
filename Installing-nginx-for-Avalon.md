1. Install prerequisites:
  * Generalized Install:
    1. distro-specific build tools
    1. libssl (with dev headers)
    1. libpcre3 (with dev headers)
    1. zlib (with dev headers)
    1. mediainfo
    1. ffmpeg
  * RedHat/CentOS Specific:
    1. `sudo su - root`
    1. `yum groupinstall 'Development Tools'`
    1. `yum install openssl openssl-devel`
    1. `yum install pcre pcre-devel`
    1. `yum install zlib zlib-devel`
    1. `yum install mediainfo`
    1. `yum install ffmpeg`
    1. As one large command: `yum groupinstall 'Development Tools' && yum install -y openssl openssl-devel pcre pcre-devel zlib zlib-devel mediainfo ffmpeg`
   
  

1. Checkout and build nginx with rtmp and vod modules:
   1.  Clone nginx, rtmp, and vod:
     1.  `git clone https://github.com/nginx/nginx.git && cd nginx && git checkout $(git describe --tags) && cd ..`
     1.  `git clone https://github.com/arut/nginx-rtmp-module.git && cd nginx-rtmp-module && git checkout $(git describe --tags) && cd ..`
     1.  `git clone https://github.com/kaltura/nginx-vod-module.git && cd nginx-vod-module && git checkout $(git describe --tags) && cd ..`
    1.  Build nginx:
      1.  `cd nginx`
      1.  `./auto/configure --with-file-aio --with-cc-opt="-O3" --add-module=../nginx-rtmp-module --add-module=../nginx-vod-module --with-http_auth_request_module --with-http_sub_module`
      1.  `sudo make install`

3. Create a user called `nginx` with read-access rights to your streaming files.
   1. Create the user: `usseradd nginx`
   1. Grant read-access to nginx:
      1.  Locate your streaming files:
        * In an already configured avalon open `config/avalon.yml` and look in the `streaming` block for `content_path`
        * If you have not yet installed avalon, you will need to create a location.  When installed avalon make sure your `content_path` in the `streaming` block within `config/avalon.yml` points to this location.
       1.  Either set read permissions for all users the `content_path` directory or add `ngnix` to a group that has read permissions to the directory.  Typical avalon installs have this directory owned by the matterhorn user with read permission to all users.
    

1. Create your nginx conf:
    1.  If not root: `sudo su - root`
    1.  `mv /usr/local/nginx/conf/nginx.conf /usr/local/nginx/conf/nginx.conf.original && touch /usr/local/nginx/conf/nginx.conf`
    1.  Insert the content [example conf file](https://github.com/avalonmediasystem/config-files/blob/master/nginx/nginx.conf.example) into `/usr/local/nginx/conf/nginx.conf` using your text editor of choice.
    1.  In `/usr/local/nginx/conf/nginx.conf` edit:
       * `PATH/TO/STREAMFILES` to point to the `content_path` from `config/avalon.yml`.  This needs to changed in two locations, the `rtmp` block and and the `http` block.
       * `AVALON_BASE_URL` with the url of your avalon rails app.  This needs to changed in two locations, the `rtmp` block and and the `http` block.
       *  The `listen` port in the `http` block.  Select a port that does not impact other services you are running.  If you are not running anything on 1817, the default is fine.
       * (Optional) Change `resolver` in the `http` block from `8.8.8.8` to a local DNS server if desired.

1. Start nginx `/usr/local/nginx/sbin/nginx`
        
    Creating a startup/init script for nginx is distro-specific, but nginx itself is [easy to control from the command line](https://www.nginx.com/resources/wiki/start/topics/tutorials/commandline/), so creating a start/stop/reload/restart script shouldn't be difficult.  You can find init scripts for many distros [here](https://www.nginx.com/resources/wiki/start/topics/examples/initscripts/).

1. In your avalon app open `config/avalon.yml` and under the proper environment (`development`, `test`, or `production`) set the `server` and `_base` paths in the streaming block (the ports are the ones set in `nginx.conf`):
  * `server: nginx`
  * `rtmp_base: rtmp://server.library.somewhere.edu:1935/avalon`
  * `http_base: http://server.library.somewhere.edu:1817/avalon`

1.  Update preexisting content if applicable.  If you have streaming content in your directory (due to previously using another streaming server for this Avalon instance) you need to update it.  If this is a fresh install, you can skip this step.  To update your content:
  1.  Log into the server hosting your Avalon rails app
  1.  Go to the root directory of your Avalon rails app and run `rails c` if you are in the development environment.  If you are in test or production run: `cd script && RAILS_ENV=environment bundle exec script/rails c` replacing environment with the applicable environment. 
  1.  Once the rails console has launched run `Derivative.find_each { |d| d.set_streaming_locations!; d.save }` to update your derivatives.  

1.  Restart your Avalon rails app.
