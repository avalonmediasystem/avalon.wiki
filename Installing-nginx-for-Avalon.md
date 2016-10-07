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
    1. As one large command: `yum install -y openssl openssl-devel pcre pcre-devel zlib zlib-devel mediainfo ffmpeg`
   
  

1. Checkout and build nginx with rtmp and vod modules:
   1.  Clone nginx, rtmp, and vod:
     1.  `git clone https://github.com/nginx/nginx.git && cd nginx && git checkout $(git describe --tags) && cd ..`
     1.  `git clone https://github.com/arut/nginx-rtmp-module.git && cd nginx-rtmp-module && git checkout -b $(git describe --tags) && cd ..`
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
       1.  Either set read permissions for all users the `content_path` directory or add `ngnix` to a group that has read permissions to the directory.
    

4. Create `/usr/local/nginx/conf/nginx.conf` (making sure to replace `/PATH/TO/STREAMFILES` and `AVALON_BASE_URL` with appropriate values):

        user nginx;
        worker_processes 4;

        events {
          worker_connections 1024;
        }

        rtmp {
          server {
            listen 1935;
            chunk_size 4000;

            application avalon {
              play /PATH/TO/STREAMFILES;
              on_play http://AVALON_BASE_URL/authorize.txt;
            }
          }
        }
          
        http {
          server {
            listen 80;

            vod_mode local;
            vod_last_modified 'Sun, 19 Nov 2000 08:52:00 GMT';
            vod_last_modified_types *;
            vod_metadata_cache metadata_cache 512m;
            vod_response_cache response_cache 128m;
            gzip on;
            gzip_types application/vnd.apple.mpegurl;
            open_file_cache          max=1000 inactive=5m;
            open_file_cache_valid    2m;
            open_file_cache_min_uses 1;
            open_file_cache_errors   on;
            
            location ~ ^/avalon/(?<stream>.+)/(?<resource>.+\.(?:m3u8|ts)) {
              alias /PATH/TO/STREAMFILES/$stream;
              vod hls;

              set $token "$arg_token";
              add_header X-Stream-Auth-Token "$token";
              
              sub_filter_types application/vnd.apple.mpegurl;
              sub_filter_once off;
              sub_filter '.ts' ".ts?token=$token";

              auth_request /auth;
              add_header Access-Control-Allow-Headers '*';
              add_header Access-Control-Expose-Headers 'Server,range,Content-Length,Content-Range';
              add_header Access-Control-Allow-Methods 'GET, HEAD, OPTIONS';
              add_header Access-Control-Allow-Origin '*';
              expires 100d;
            }

            location = /auth {
              resolver 127.0.0.11;
              proxy_pass http://AVALON_BASE_URL/authorize.txt?token=$token&name=$stream;
              proxy_pass_request_body off;
              proxy_set_header Content-Length "";
              proxy_set_header X-Original-URI $request_uri;
            }

            location /crossdomain.xml {
              default_type text/xml;
              return 200 '<?xml version="1.0"?>
                <!DOCTYPE cross-domain-policy SYSTEM "http://www.adobe.com/xml/dtds/cross-domain-policy.dtd">
                <cross-domain-policy>
                  <site-control permitted-cross-domain-policies="all"/>
                  <allow-access-from domain="*" secure="false"/>
                  <allow-http-request-headers-from domain="*" headers="*" secure="false"/>
                </cross-domain-policy>';
              expires 24h;
            }
          }
        }

5. Start nginx:

        /usr/local/nginx/sbin/nginx
        
    Creating a startup/init script for nginx is distro-specific, but nginx itself is [easy to control from the command line](https://www.nginx.com/resources/wiki/start/topics/tutorials/commandline/), so creating a start/stop/reload/restart script shouldn't be difficult.

6. Configure Avalon with the following streaming server values:

        STREAM_SERVER=nginx
        STREAM_HTTP_BASE=http://NGINX_HOST:NGINX_HTTP_PORT/avalon
        STREAM_RTMP_BASE=rtmp://NGINX_HOST/avalon