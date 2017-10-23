Posterior a la instalación de php-fpm se debe editar el archivo de configuración del serverblock en **etc/nginx/sites-available/grupo05.mosorio.me.conf**   aquí se debe agregar el nuevo document_root para opencart el cual es **/srv/www/opencart**, agregar **index.php** al index y las lineas de **fastcgi**  resultando el siguiente archivo de configuración para el serverblock:

    server{
      listen 80;
      server_name grupo05.mosorio.me;

      root   /srv/www/opencart;
      index  index.php index.html index.htm;
      try_files $uri $uri/ =404;    

      location ~ \.php$ {
        fastcgi_split_path_info ^(.+\.php)(/.+)$;
        fastcgi_pass   127.0.0.1:9091;
        fastcgi_index  index.php;
        fastcgi_param  SCRIPT_FILENAME  $document_root$fastcgi_script_name;
        include        fastcgi_params;
        include  /etc/nginx/mime.types;
      }

      error_page   500 502 503 504  /50x.html;
      location = /50x.html {
          root /srv/www/opencart;
      }

      location ~ /\.ht {
        deny all;
      }
    }

También se deben modificar los archivos **etc/php.ini** y **etc/php-fpm.d/www.conf**.

* **etc/php.ini:** se debe dejar cgi.fix_pathinfo = 0
* **etc/php-fpm.d/www.conf:** se debe configurar el listen, usuario, grupo, listen owner y listen group.


    `listen = 127.0.0.1:9091` 

    `listen.owner = nobody`

    `listen.group = nobody`

    `user = grupo05 ;nginx`

    `group = grupo05 ;nginx`