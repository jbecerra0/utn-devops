FROM php:7.4-apache

# Redirigir repositorios de Debian Bullseye al servidor histórico (archive)
RUN sed -i 's|http://deb.debian.org/debian|http://archive.debian.org/debian|g' /etc/apt/sources.list && \
    sed -i 's|http://deb.debian.org/debian-security|http://archive.debian.org/debian-security|g' /etc/apt/sources.list && \
    sed -i '/bullseye-updates/d' /etc/apt/sources.list

# Instalo paquetes complementarios
RUN apt-get -o Acquire::Check-Valid-Until=false update && apt-get install --no-install-recommends -y \
    libmcrypt-dev \
    mariadb-client \
    libmagickwand-dev \
    git \
    zip \
    zlib1g-dev \
    libzip-dev \
    libonig-dev \
    && rm -rf /var/lib/apt/lists/*

# Fijo imagick-3.7.0 porque versiones más nuevas requieren PHP 8+
RUN pecl install imagick-3.7.0 \
    && docker-php-ext-enable imagick

# Instalo extensiones de PHP y activo mod_rewrite
RUN docker-php-ext-install pdo_mysql zip mbstring \
    && a2enmod rewrite

# Instalo Composer
RUN curl -sS https://getcomposer.org/installer | php -- --install-dir=/usr/local/bin --filename=composer \
    && chmod +x /usr/local/bin/composer
