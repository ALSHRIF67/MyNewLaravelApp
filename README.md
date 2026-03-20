MyNewLaravelApp

A modern Laravel application integrated with NativePHP/Mobile for building mobile-friendly web apps. This project allows you to run the Laravel backend and access it from your local network via IP.

Features

- Built with Laravel 12 and PHP 8.2
- Scaffolding using Laravel Breeze
- Frontend assets built with Vite + TailwindCSS
- Mobile-friendly via NativePHP/Mobile
- Database support: MySQL (configured in .env)
- Easily accessible from other devices on your local network

Installation

1. Clone the repository:
git clone https://github.com/ALSHRIF67/MyNewLaravelApp.git
cd MyNewLaravelApp

2. Install PHP dependencies:
composer install

3. Install Node dependencies and build assets:
npm install
npm run build

4. Set up the environment file:
copy .env.example .env
php artisan key:generate

5. Configure the database in .env (MySQL):
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=your_database
DB_USERNAME=your_username
DB_PASSWORD=your_password

6. Run migrations:
php artisan migrate

Running the Project

1. Start the Laravel development server:
php artisan serve --host=0.0.0.0 --port=8000

2. Access the project:
- On the host machine: http://localhost:8000
- On devices in the same network: http://YOUR_LOCAL_IP:8000

3. Start Vite for hot-reloading:
npm run dev -- --host

NativePHP Integration

This project is ready for NativePHP/Mobile integration. You can build mobile-friendly apps that communicate directly with your Laravel backend via IP.

composer require nativephp/mobile --ignore-platform-reqs

Contributing

1. Fork the repository
2. Create your feature branch: git checkout -b feature-name
3. Commit your changes: git commit -m "Add feature"
4. Push to the branch: git push origin feature-name
5. Open a Pull Request

License

This project is licensed under the MIT License.