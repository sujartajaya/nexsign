
FROM php:8.4-fpm-bookworm

LABEL maintainer="NexSign Development"
LABEL description="NexSign Laravel PHP Runtime"

# Install system dependencies
RUN apt-get update && apt-get install -y \
    git \
    curl \
    unzip \
    zip \
    libzip-dev \
    libpng-dev \
    libjpeg62-turbo-dev \
    libfreetype6-dev \
    libonig-dev \
    libicu-dev \
    libxml2-dev \
    && rm -rf /var/lib/apt/lists/*

# Configure GD
RUN docker-php-ext-configure gd \
    --with-freetype \
    --with-jpeg

# Install PHP extensions
RUN docker-php-ext-install -j$(nproc) \
    pdo \
    pdo_mysql \
    mbstring \
    exif \
    pcntl \
    bcmath \
    gd \
    zip \
    intl \
    opcache

# Install Redis extension
RUN pecl install redis \
    && docker-php-ext-enable redis

# Install Composer
COPY --from=composer:2 \
    /usr/bin/composer \
    /usr/bin/composer

# PHP configuration
COPY php.ini /usr/local/etc/php/conf.d/nexsign.ini

WORKDIR /var/www/backend

EXPOSE 9000

CMD ["php-fpm"]
