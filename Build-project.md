# Up containers
    docker-compose up

# Migrate database
    docker-compose run --rm app python manage.py migrate

# Create super user (Optional)
    docker-compose run --rm app python manage.py createsuperuser
