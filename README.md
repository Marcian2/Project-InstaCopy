# 📸 InstaCopy - Instagram Clone

<p align="center">
  <img src="public/insta-logo.png" alt="InstaCopy Logo" width="120">
</p>

<p align="center">
  <strong>A modern Instagram clone built with Laravel, Vue.js, and Inertia.js</strong>
</p>

<p align="center">
  <a href="https://github.com/Marcian2/Project-InstaCopy"><img src="https://img.shields.io/badge/status-in%20development-yellow" alt="Development Status"></a>
  <a href="https://github.com/Marcian2/Project-InstaCopy"><img src="https://img.shields.io/badge/Laravel-11-red" alt="Laravel 11"></a>
  <a href="https://github.com/Marcian2/Project-InstaCopy"><img src="https://img.shields.io/badge/Vue.js-3-green" alt="Vue.js 3"></a>
  <a href="https://github.com/Marcian2/Project-InstaCopy"><img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT License"></a>
</p>

---

## 🎯 Project Overview

**InstaCopy** is a full-stack Instagram clone that demonstrates modern web development practices and continuous development workflow. This project showcases professional development standards, consistent daily progress, and real-world application architecture.

### 📚 Tutorial Reference
This project follows the comprehensive tutorial by [John Weeks Dev](https://www.youtube.com/watch?v=MjkamZQJY_8&list=LL&index=9&t=417s&ab_channel=JohnWeeksDev), implementing best practices for Laravel and Vue.js development.

## 🚀 Tech Stack

- **Backend**: Laravel 11 (PHP 8.2+)
- **Frontend**: Vue.js 3 with Composition API
- **Routing**: Inertia.js for SPA experience
- **Styling**: Tailwind CSS
- **Icons**: Vue Material Design Icons
- **Database**: SQLite (Development) / MySQL (Production)
- **Authentication**: Laravel Breeze with Inertia
- **Build Tool**: Vite

## ✨ Features (Current Implementation)

### 🎉 Completed Features
- [x] **Instagram-Style Responsive Layout** - Complete desktop sidebar and mobile navigation
- [x] **Dynamic Navigation Components** - Interactive menu items with Material Design icons
- [x] **Search Interface** - Visual search bar component
- [x] **User Profile Section** - Right sidebar with user info and suggestions
- [x] **Material Design Icons Integration** - Navigation icons for all menu items
- [x] **Mobile-First Design** - Responsive layout with mobile bottom navigation
- [x] **Create Post State Management** - Ready for post creation functionality
- [x] **Create Post Overlay Component** - Foundation component for post creation modal

### 🔄 In Development
- [ ] Post Creation Modal Interface
- [ ] Photo Upload & Display
- [ ] Feed/Timeline Content
- [ ] User Authentication Integration
- [ ] Functional Search
- [ ] Like & Comment System
- [ ] Follow/Unfollow Users
- [ ] Stories Feature
- [ ] Direct Messaging
- [ ] Search Functionality
- [ ] Real-time Notifications

### 🔮 Future Enhancements
- [ ] Image Filters
- [ ] Story Highlights
- [ ] Dark Mode
- [ ] Mobile App (React Native)
- [ ] Progressive Web App (PWA)

## 📦 Installation

### Prerequisites
- PHP 8.2+
- Composer
- Node.js 18+
- NPM or Yarn

### Setup Instructions

1. **Clone the repository**
   ```bash
   git clone https://github.com/Marcian2/Project-InstaCopy.git
   cd Project-InstaCopy
   ```

2. **Install PHP dependencies**
   ```bash
   composer install
   ```

3. **Install Node dependencies**
   ```bash
   npm install
   ```

4. **Environment setup**
   ```bash
   cp .env.example .env
   php artisan key:generate
   ```

5. **Database setup**
   ```bash
   php artisan migrate
   php artisan db:seed
   ```

6. **Build assets**
   ```bash
   npm run dev
   ```

7. **Start the development server**
   ```bash
   php artisan serve
   ```

Visit `http://localhost:8000` to view the application.

## 🏗️ Development Workflow

This project demonstrates a **professional development approach**:

### 📅 Daily Development Schedule
- **Consistent commits**: Regular daily progress tracking
- **Feature branches**: Organized development workflow
- **Code reviews**: Self-review and documentation
- **Testing**: Unit and feature test implementation

### 🎯 Development Principles
- **Clean Code**: Following PSR standards and Vue.js best practices
- **Component Architecture**: Reusable Vue components
- **API Design**: RESTful API endpoints
- **Database Design**: Normalized schema with relationships
- **Security**: Authentication, authorization, and input validation

## 📁 Project Structure

```
├── app/
│   ├── Http/Controllers/     # API Controllers
│   ├── Models/              # Eloquent Models
│   └── ...
├── resources/
│   ├── js/
│   │   ├── Components/      # Vue Components
│   │   ├── Layouts/         # Page Layouts
│   │   └── Pages/           # Inertia Pages
│   ├── css/                 # Tailwind CSS
│   └── views/               # Blade Templates
├── routes/
│   ├── web.php              # Web Routes
│   └── auth.php             # Authentication Routes
└── database/
    ├── migrations/          # Database Migrations
    └── seeders/             # Database Seeders
```

## 🧪 Testing

```bash
# Run all tests
php artisan test

# Run with coverage
php artisan test --coverage
```

## 🚀 Deployment

The application is designed to be easily deployable to various platforms:

- **Laravel Forge**
- **Digital Ocean**
- **AWS**
- **Heroku**

## 📈 Progress Tracking

This project serves as a **portfolio demonstration** of:
- Consistent development practices
- Modern web development skills
- Full-stack application architecture
- Professional code organization
- Git workflow management

## 🤝 Contributing

While this is primarily a learning project, contributions and suggestions are welcome:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📝 License

This project is open-sourced software licensed under the [MIT license](https://opensource.org/licenses/MIT).

## 👨‍💻 Developer

**Marcian Suta** - Computer Science Student  
📧 suta.marcian@yahoo.com  
🐙 [GitHub Profile](https://github.com/Marcian2)

---

<p align="center">
  <strong>⭐ Star this repository if you find it helpful!</strong>
</p>

<p align="center">
  <em>This project demonstrates continuous learning and professional development practices in modern web development.</em>
</p>
