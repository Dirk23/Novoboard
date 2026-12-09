# docker/nginx/Dockerfile
# Build-Kontext ist das Repo-Root (siehe README/Deployment):
#   docker build -f docker/nginx/Dockerfile -t hildebrandit/novoboard-nginx:latest .
FROM nginx:mainline-alpine

# App-Dateien (statisch ausgeliefert) + Konfiguration
COPY projekt/public/ /var/www/html/public/
COPY docker/nginx/default.conf /etc/nginx/conf.d/default.conf

RUN rm -f /usr/share/nginx/html/index.html /usr/share/nginx/html/50x.html

EXPOSE 80
