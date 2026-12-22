FROM wordpress:php8.3-apache

ARG APACHE_PORT=8085

RUN sed -i "s/^Listen 80$/Listen ${APACHE_PORT}/" \
        /etc/apache2/ports.conf \
    && sed -i "s/<VirtualHost \*:80>/<VirtualHost *:${APACHE_PORT}>/" \
        /etc/apache2/sites-available/000-default.conf \
    && grep -Fx "Listen ${APACHE_PORT}" \
        /etc/apache2/ports.conf \
    && grep -F "<VirtualHost *:${APACHE_PORT}>" \
        /etc/apache2/sites-available/000-default.conf \
    && apache2ctl configtest

EXPOSE ${APACHE_PORT}
