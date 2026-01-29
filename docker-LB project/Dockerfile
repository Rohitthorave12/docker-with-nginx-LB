FROM nginx:latest

# Removes the default config to avoid conflicts
RUN rm /etc/nginx/conf.d/default.conf

# Copies your local config into the container
COPY nginx.conf /etc/nginx/conf.d/

EXPOSE 80

# Corrected the spelling of 'daemon'
CMD ["nginx", "-g", "daemon off;"]