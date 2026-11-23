FROM php:7.4-apache

# 変更メモ:
# 以前は docker-php-ext-install と同じ RUN ブロック内に
# `git clone https://github.com . && \` があったが削除済み。
# 現在は git 導入と PHP 拡張インストールを分離している。
RUN apt-get update \
    && apt-get install -y --no-install-recommends git \
    && rm -rf /var/lib/apt/lists/*

RUN docker-php-ext-install \
    pdo_mysql \
    mysqli

WORKDIR /var/www/html