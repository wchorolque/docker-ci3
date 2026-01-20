FROM php:7.4-apache

# Copy the custom INI file into the conf.d directory
# https://forums.docker.com/t/docker-setup-for-consistent-php-configuration/150543
# COPY php-ini-overrides.ini /usr/local/etc/php/conf.d/php-ini-overrides.ini

RUN apt-get update && apt-get install -y \
    curl \
    build-essential \
    libssl-dev \
    zlib1g-dev \
    libpng-dev \
    libjpeg-dev \
    libfreetype6-dev \
    libicu-dev \
    libzip-dev \
    libonig-dev \
    zip \
    unzip \
    git \
    vim

#RUN docker-php-ext-configure gd --with-freetype-dir=/usr/include/ --with-jpeg-dir=/usr/include/
RUN docker-php-ext-install mysqli pdo pdo_mysql zip mbstring gd intl opcache

# Install Xdebug
#  pecl install is used for extensions not bundled with PHP source
#RUN pecl install xdebug \
#    && docker-php-ext-enable xdebug

#  Configure Xdebug settings in a new .ini file
#RUN echo "xdebug.mode=develop,debug" >> /usr/local/etc/php/conf.d/docker-php-ext-xdebug.ini
#RUN echo "xdebug.client_host=host.docker.internal" >> /usr/local/etc/php/conf.d/docker-php-ext-xdebug.ini
#  Port 9003 is the default for Xdebug 3, older Xdebug 2 used 9000
#RUN echo "xdebug.client_port=9003" >> /usr/local/etc/php/conf.d/docker-php-ext-xdebug.ini
#  xdebug.start_with_request=yes automatically starts a debugging session for every request
#RUN echo "xdebug.start_with_request=yes" >> /usr/local/etc/php/conf.d/docker-php-ext-xdebug.ini


RUN a2enmod rewrite

RUN chown -R www-data:www-data /var/www/html/

EXPOSE 80

# CMD ["apache2-foreground"]

