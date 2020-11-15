# Laravel

## Project Name

### Configuration Steps
1. Pull the Repo.
2. Run `composer update`.
3. Create database.
4. Rename `.env.example` to `.env`.
5. Change the database credentials in `.env` file.
6. Run this migration command `php artisan migrate`.
7. Run this seeder command `php artisan db:seed`.
8. Run this command `php artisan key:generate`.
9. Run command `php artisan jwt:secret`.
10. Run `php artisan serve`.
11. Project will be available on `http://127.0.0.1:8000`
12. Import files from `Postman Collection` folder in postman.


# Node

## Project Name

### Configuration Steps

1. Pull the Repo.
2. Run `npm install`.
3. Create database.
4. Rename `example.env.js` to `env.js`. (file path: app/config)
5. Change the database credentials in `env.js` file.
6. Run `node server` OR `nodemon server`.
7. Import postman collection from `PostmanCollection` folder and import it in postman. (file path: app/extras)
8. Hit request from your postman on `Database Sync` request. (All tables will be created in database).
9. Run this migration command `npx sequelize-cli db:migrate`.
10. Run this seeder command `npx sequelize-cli db:seed:all`.
11. Run `node server` OR `nodemon server`.
12. Project will be available on `http://localhost:8080`
