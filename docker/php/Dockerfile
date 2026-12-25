FROM php:8.4-fpm

RUN apt-get update && apt-get install -y --no-install-recommends \
        git unzip libzip-dev $PHPIZE_DEPS \
    && docker-php-ext-install pdo_mysql zip opcache \
    && rm -rf /var/lib/apt/lists/*

RUN pecl install opentelemetry \
    && docker-php-ext-enable opentelemetry \
    && rm -rf /tmp/pear    

COPY --from=composer:2 /usr/bin/composer /usr/bin/composer

WORKDIR /var/www/html
