# track_new

A full-featured web application built with the Laravel framework.

## Tech Stack

- PHP / Laravel
- Blade templating
- MySQL database
- Vite (asset bundling)

## Getting Started

    composer install
    cp .env.example .env
    php artisan key:generate
    php artisan migrate --seed
    npm install
    npm run dev

## Testing

    php artisan test

## CI

GitHub Actions runs composer install and PHP syntax checks on every push.

## License

MIT