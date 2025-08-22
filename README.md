# Laravel Admin Pro

A modern, Docker-based Laravel admin panel with advanced CRUD operations, user management, and role-based access control.

## Features

-   **Advanced CRUD Generation**: Create and manage database records with auto-generated forms and views
-   **User Management**: Complete user authentication with roles and permissions
-   **Role-Based Access Control**: Secure access management for different user levels
-   **Module Manager**: Dynamic module creation and management
-   **Data Export**: Export data in various formats
-   **Media Management**: File upload and media handling
-   **Dashboard Analytics**: Real-time statistics and data visualization
-   **Responsive Design**: Mobile-friendly admin interface

## Tech Stack

-   **Backend**: Laravel 8, PHP 7.4
-   **Database**: MySQL 8.0
-   **Caching**: Redis
-   **Frontend**: Bootstrap, AdminLTE, Laravel Mix
-   **Infrastructure**: Docker, Apache

## Quick Start with Docker

1. **Clone the repository**

    ```bash
    git clone https://github.com/khalil7899/laravel-admin-pro.git
    cd laravel-admin-pro
    ```

2. **Start with Docker**

    ```bash
    docker-compose up -d --build
    ```

3. **Install dependencies**

    ```bash
    docker-compose exec app composer install --no-dev --optimize-autoloader
    ```

4. **Setup Laravel**

    ```bash
    docker-compose exec app php artisan key:generate
    docker-compose exec app php artisan migrate
    docker-compose exec app php artisan db:seed --class=LaraAdminSeeder
    docker-compose exec app php artisan storage:link
    ```

5. **Access the application**
    - URL: `http://localhost:8000`
    - Default login credentials will be created during seeding

## Development

The application runs in Docker containers:

-   **app**: Laravel application (Apache + PHP 7.4)
-   **db**: MySQL 8.0 database
-   **redis**: Redis for caching and sessions
-   **node**: Asset compilation

## Environment Configuration

Copy `.env.example` to `.env` and configure:

```env
DB_HOST=db
DB_DATABASE=laraadmin
DB_USERNAME=laraadmin
DB_PASSWORD=password

REDIS_HOST=redis
CACHE_DRIVER=redis
SESSION_DRIVER=redis
```

## Contributing

This project is part of my portfolio demonstrating Laravel development skills with Docker containerization.
