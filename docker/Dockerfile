FROM php:8.2-fpm
LABEL maintainer="boitata@leroymerlin.com.br"

USER root:root

COPY --from=composer:2.8 /usr/bin/composer /usr/local/bin/composer

RUN apt-get update -qq \
  && apt-get install -qq --no-install-recommends \
    git zip unzip \
    libzip-dev libssl-dev \
    zlib1g-dev libicu-dev \
    && apt-get clean

RUN pecl install xdebug-3.4.2 \
  && docker-php-ext-enable \
    xdebug \
  && docker-php-ext-configure  \
    intl \
  && docker-php-ext-install  \
    intl pcntl zip \
  && rm -rf /tmp/*

RUN cd /tmp \
  && git clone https://github.com/confluentinc/librdkafka -b v2.16.0 \
  && cd librdkafka \
  && ./configure \
  && make \
  && make install \
  && rm -rf /tmp/*

RUN pecl install rdkafka-6.0.5 \
  && docker-php-ext-enable \
    rdkafka \
    xdebug \
  && rm -rf /tmp/*

ARG UID=1000
ARG GID=1000

RUN groupmod -g ${GID} www-data \
  && usermod -u ${UID} -g www-data www-data \
  && mkdir -p /var/www/html \
  && chown -hR www-data:www-data \
    /var/www \
    /usr/local/

COPY custom.ini /usr/local/etc/php/conf.d/custom.ini

USER www-data:www-data
WORKDIR /var/www/html
ENV PATH=$PATH:/var/www/.composer/vendor/bin
