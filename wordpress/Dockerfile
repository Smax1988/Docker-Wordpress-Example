FROM php:8.3-apache

RUN docker-php-ext-install mysqli

RUN apt-get update \
    && apt-get install -y libpng-dev libjpeg-dev libzip-dev libicu-dev \
    && docker-php-ext-configure gd --with-jpeg \
    && docker-php-ext-install gd exif zip intl \
    && rm -rf /var/lib/apt/lists/*

RUN a2enmod rewrite

RUN curl -o /tmp/wordpress.tar.gz https://wordpress.org/latest.tar.gz \
    && tar -xzf /tmp/wordpress.tar.gz -C /var/www/html --strip-components=1 \
    && rm /tmp/wordpress.tar.gz \
    && chown -R www-data:www-data /var/www/html

EXPOSE 80

CMD ["apache2-foreground"]
