simple config: nginx.conf
```ruby
events {}

https {
  include mime.types;

  server {
    listen 80;
    server_name 192.168.0.1;

    root /site/demo;
    try_files $uri /cat.png /default.png /friendly_404;

    location /friendly_404 {
      return 404 "Sorry, that file could not be found";
    }

    location /greet {
      return 200 "Hello User";
    }
  }
}
