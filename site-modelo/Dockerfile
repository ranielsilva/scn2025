FROM nginx:stable-alpine
LABEL Author="Byron Lanverly"

# copia os arquivos do site para a pasta padrão do nginx
COPY ./site /usr/share/nginx/html
COPY default.conf /etc/nginx/conf.d/default.conf

# permissões mínimas
RUN chmod -R 755 /usr/share/nginx/html

EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
