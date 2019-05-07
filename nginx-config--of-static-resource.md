example:  





location /{
             #rewrite ^/(.*)$ index.html break;
            try_files $uri $uri/ /index.html;
            add_header Cache-Control no-store;
         }

        location /app {
            alias /home/test/sy/client/dist/;
            gzip_static on;
            expires max;
            add_header Cache-Control public;
        }

