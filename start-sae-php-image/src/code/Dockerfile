FROM alpine:3.24
LABEL maintainer="sae@aliyun.com"
ENV TZ=Asia/Shanghai

# Install PHP, FPM and their extensions from the same supported Alpine branch.
RUN apk add --no-cache nginx tzdata \
        'php84>=8.4.29' 'php84-fpm>=8.4.29' php84-opcache \
        php84-ctype php84-curl php84-dom php84-fileinfo php84-iconv \
        php84-mbstring php84-openssl php84-pdo_sqlite php84-phar php84-posix \
        php84-session php84-simplexml php84-sodium php84-sqlite3 php84-tokenizer \
        php84-xml php84-xmlreader php84-xmlwriter \
        php84-gd php84-pdo_mysql php84-bcmath php84-mysqli php84-zip \
        php84-pecl-redis php84-pecl-swoole \
    && mkdir -p /usr/local/bin /usr/local/sbin \
    && ln -sf /usr/bin/php84 /usr/local/bin/php \
    && ln -sf /usr/sbin/php-fpm84 /usr/local/sbin/php-fpm \
    && addgroup -g 1000 -S www \
    && adduser -H -s /sbin/nologin -S -D -u 1000 -G www www \
    && mkdir -p /run/nginx /var/www/html \
    && echo "${TZ}" > /etc/timezone

WORKDIR /var/www/html
COPY www.conf /etc/php84/php-fpm.d/www.conf
COPY default.conf /etc/nginx/http.d/default.conf
COPY index.php ./
COPY run.sh /run.sh
RUN chmod +x /run.sh && php -l index.php && php-fpm -t && nginx -t

EXPOSE 80
CMD ["/run.sh"]
