# WordPress image with the TNT Private Boxing theme, plugins and uploads included.
# The build context is the wordpress/ folder. WordPress core comes from the official image.
#
# Built and pushed to GHCR by .github/workflows/deploy-hostinger.yml on every merge to main.
FROM wordpress:6-apache

# WordPress (www-data) must be able to write to wp-content, for example for uploads and cache.
# --chown sets the owner in the same layer. A separate "RUN chown -R" would copy the whole folder again.
COPY --chown=www-data:www-data wp-content/ /var/www/html/wp-content/
