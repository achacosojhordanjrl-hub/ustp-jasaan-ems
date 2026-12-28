FROM php:8.3-apache

# PHP extensions: MySQL access and XLSX export
RUN apt-get update \
    && apt-get install -y --no-install-recommends libzip-dev \
    && docker-php-ext-install pdo_mysql zip \
    && rm -rf /var/lib/apt/lists/*

# Upload limits (event images are up to 10MB)
RUN { \
      echo "upload_max_filesize=10M"; \
      echo "post_max_size=12M"; \
      echo "date.timezone=Asia/Manila"; \
      echo "display_errors=Off"; \
      echo "log_errors=On"; \
    } > /usr/local/etc/php/conf.d/ems.ini

COPY . /var/www/html/

EXPOSE 80
