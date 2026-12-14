# PHP 8.2 reaches end of life in December 2026
FROM php:8.4-fpm-alpine

# The php image does not include Composer; copy it from the official image
COPY --from=composer:2 /usr/bin/composer /usr/bin/composer

# Composer needs unzip (or git) to unpack packages
RUN apk add --no-cache unzip git

WORKDIR /var/www/html
COPY . .
RUN composer install --no-dev --optimize-autoloader --no-interaction \
    && chown -R www-data:www-data storage bootstrap/cache

USER www-data
CMD ["php-fpm"]
EXPOSE 9000
# This Dockerfile sets up a PHP 8.4 FPM environment using Alpine Linux.
