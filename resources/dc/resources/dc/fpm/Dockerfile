FROM php:8.1-fpm

WORKDIR /app

# Fix debconf warnings upon build
ARG DEBIAN_FRONTEND=noninteractive
ENV COMPOSER_ALLOW_SUPERUSER=1
ENV TZ=Europe/Brussels
COPY --from=mlocati/php-extension-installer /usr/bin/install-php-extensions /usr/local/bin/
ADD --chmod=755 https://github.com/phingofficial/phing/releases/download/3.1.2/phing-3.1.2.phar /usr/local/bin/phing


RUN set -ex \
    && echo "### apt-get ###" \
    && apt-get update \
    && apt-get --yes --no-install-recommends install \
        ca-certificates \
        gdebi \
        wget


# https://github.com/mlocati/docker-php-extension-installer
# System dependencies are installed (and build-only ones removed) automatically.
RUN set -ex \
    && echo "### PHP extensions ###" \
    && install-php-extensions \
        @composer \
        gd \
        imap \
        intl \
        ldap \
        pdo_pgsql \
        pgsql \
        ssh2-1.3.1 \
        xdebug \
        xsl \
        zip


RUN set -ex \
    && echo "### Cleaning ###" \
    && apt-get clean \
    && rm -rf \
        /var/lib/apt/lists/* \
        /tmp/* \
        /var/tmp/* \
        /usr/share/doc/*


COPY resources/dc/fpm/99-php-settings.ini /usr/local/etc/php/conf.d/
COPY . /app
