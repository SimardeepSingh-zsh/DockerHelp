# "latest" follows nginx mainline; the stable branch gets only fixes.
# For a fully non-root proxy use nginxinc/nginx-unprivileged (listen on 8080).
FROM nginx:stable-alpine

COPY nginx.conf /etc/nginx/nginx.conf

CMD ["nginx", "-g", "daemon off;"]
