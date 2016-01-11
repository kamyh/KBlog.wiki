## Setup

1. Clone the repository
2. Go to the projet directory
3. Install Composer
4. Generate key

        php artisan key.generate
5. Create a database. Ex: db_blog
6. Complete .env file
7. Deploy the database

        php artisan migrate --seed" //remove --seed if you donn't want the seeded db

### Setup on shared hosting