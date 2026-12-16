FROM php:8.3-fpm-bookworm

RUN apt-get update \
    && apt-get install -y --no-install-recommends \
        libfreetype6-dev libicu-dev libjpeg62-turbo-dev \
        libpng-dev libpq-dev libxml2-dev libxslt1-dev libzip-dev \
    && docker-php-ext-configure gd --with-freetype --with-jpeg \
    && docker-php-ext-install -j2 \
        exif gd intl opcache pgsql pdo_pgsql soap xsl zip \
    && rm -rf /var/lib/apt/lists/*

RUN printf '%s\n' \
    'max_input_vars = 5000' \
    'memory_limit = 256M' \
    'upload_max_filesize = 64M' \
    'post_max_size = 70M' \
    > /usr/local/etc/php/conf.d/moodle.ini
