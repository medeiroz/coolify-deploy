# ==========================================
# Nginx serving pre-built static site
# Build must be done before: npm run build → dist/
# ==========================================
FROM nginx:alpine

# Remove default nginx static assets
RUN rm -rf /usr/share/nginx/html/*

# Copy custom nginx configuration
COPY nginx.conf /etc/nginx/nginx.conf

# Copy built static files (including pre-compressed .gz) from CI build
COPY dist /usr/share/nginx/html

# Expose port 80
EXPOSE 80

# Run nginx in the foreground (required for Docker containers)
CMD ["nginx", "-g", "daemon off;"]
