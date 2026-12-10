FROM node:22-alpine AS build
WORKDIR /app

COPY package.json package-lock.json ./
RUN npm ci

COPY . .
RUN npm run build

# nginx 1.31.11 未満には複数の脆弱性があるため (https://nginx.org/en/security_advisories.html), 修正済みの公式イメージを使う.
# nginx-unprivileged は 1.31.7 で止まっているため使わず, 同等の非 root 構成をここで作る
FROM nginx:1.31.11-alpine

# 非 root (nginx ユーザー) で動かすため, PID と一時ファイルを /tmp に移し, 書き込みが必要なディレクトリの権限を与える
RUN sed -i '/^user /d' /etc/nginx/nginx.conf \
    && sed -i 's,/run/nginx.pid,/tmp/nginx.pid,' /etc/nginx/nginx.conf \
    && sed -i '/^http {/a \    client_body_temp_path /tmp/client_temp;\n    proxy_temp_path /tmp/proxy_temp;\n    fastcgi_temp_path /tmp/fastcgi_temp;\n    uwsgi_temp_path /tmp/uwsgi_temp;\n    scgi_temp_path /tmp/scgi_temp;' /etc/nginx/nginx.conf \
    && chown -R nginx:0 /var/cache/nginx /etc/nginx/conf.d \
    && chmod -R g+w /var/cache/nginx /etc/nginx/conf.d

USER nginx

# 起動時に QUOTE_URL, CATALOG_URL と DNS リゾルバーを埋め込んで /etc/nginx/conf.d/default.conf を生成する.
# NGINX_ENTRYPOINT_LOCAL_RESOLVERS を設定すると, /etc/resolv.conf のネームサーバーが NGINX_LOCAL_RESOLVERS に入る
ENV NGINX_ENTRYPOINT_LOCAL_RESOLVERS=1
COPY nginx.conf.template /etc/nginx/templates/default.conf.template
COPY --from=build /app/dist /usr/share/nginx/html

EXPOSE 8080
