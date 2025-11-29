
FROM nginx:latest

# Remove the default configuration
RUN rm /etc/nginx/conf.d/default.conf

# Copy your custom Nginx configuration into the container
COPY . /etc/nginx/conf.d/

# Optional: copy static files (if you have any)
# COPY html/ /usr/share/nginx/html/

# Expose HTTP port
EXPOSE 81
