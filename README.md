# 🛍️ E-Commerce App (Clean Architecture)

![Flutter](https://img.shields.io/badge/Flutter-3.x-blue)
![Dart](https://img.shields.io/badge/Dart-2.x-blue)
![Architecture](https://img.shields.io/badge/Architecture-Clean-success)
![State Management](https://img.shields.io/badge/State-BLoC-orange)
![Backend](https://img.shields.io/badge/Backend-Supabase-green)
![Firebase](https://img.shields.io/badge/Notifications-Firebase-yellow)

A full-featured Flutter E-Commerce application built using Clean Architecture, BLoC/Cubit, and Supabase.  
Designed to be scalable, maintainable, and production-ready.

---

## 🚀 Features

### 🟢 Implemented

- 🔐 User Authentication (Email & Password)
- 🌐 OAuth Support (Google, Facebook, Apple - Ready)
- 🔁 Password Recovery Flow
- 👋 OnBoarding Screens
- 🏠 Home Screen with Dynamic Banner Carousel
- 🛍️ Product Listing (Grid & List View)
- 🔍 Product Search & Filtering
- 📊 Product Sorting (Price, Rating, etc.)
- 📦 Product Details with Variations
- 🏷️ Categories & Brands
- ❤️ Wishlist Management
- 🛒 Shopping Cart
- 📦 Order Management
- 👤 User Profile Management
- 📍 Address Management
- ⭐ Product Reviews & Ratings
- 💬 Real-time Chat Support
- 🔔 Notifications System
- 🎟️ Coupon System
- 🌙 Light & Dark Theme Support
- ✨ Shimmer Loading Effects
- 📱 Fully Responsive Design

### 🟡 Planned

- 📲 Push Notifications (FCM)

---

## 🏗 Project Structure

### This project follows Clean Architecture principles to ensure scalability and separation of concerns.

```
lib/
├── app/
│ ├── core/
│ │ ├── di/ # Dependency Injection (GetIt)
│ │ ├── helper/ # Helpers & utilities
│ │ ├── models/ # Shared models
│ │ ├── routing/ # App navigation
│ │ ├── services/
│ │ │ ├── network/ # API & HTTP clients
│ │ │ ├── notifications/ # Notifications handling
│ │ │ └── supabase/ # Supabase integration
│ │ ├── theming/ # Light & Dark themes
│ │ └── widgets/ # Reusable widgets
│ │
│ ├── features/
│ │ ├── auth/
│ │ ├── chat/
│ │ │ ├── data/
│ │ │ ├── logic/
│ │ │ └── ui/
│ │ ├── favorites/
│ │ │ ├── data/
│ │ │ ├── logic/
│ │ │ └── ui/
│ │ ├── home/
│ │ │ ├── data/
│ │ │ ├── logic/
│ │ │ └── ui/
│ │ ├── navigation_bar/
│ │ │ ├── logic/
│ │ │ └── ui/
│ │ ├── on_boarding/
│ │ │ ├── cubit/
│ │ │ ├── model/
│ │ │ └── ui/
│ │ ├── product_details/
│ │ │ ├── ui/
│ │ │ └── widgets/
│ │ └── settings/
│ │
│ ├── main.dart
│ └── shop.dart
```

---

## 🧠 Architecture & Design Patterns

- 🧩 Clean Architecture – Separation of layers (Data, Domain, Presentation)
- 📦 Repository Pattern – Abstracts data sources
- ⚙️ Use Case Pattern – Encapsulates business logic
- 🔄 BLoC/Cubit – Predictable state management
- 🔌 Dependency Injection (GetIt) – Loose coupling & testability

---

## 🛠 Tech Stack

- Flutter
- Dart
- Supabase (Backend & Auth)
- Firebase (Notifications)
- BLoC / Cubit
- REST APIs

---

## 🚀 Getting Started

Follow these steps to run the project locally:

1️⃣ Clone the repository

https://github.com/abdalrehmanOmairy/TStore.git

2️⃣ Navigate to the project folder

cd flutter-TStore

3️⃣ Install dependencies

flutter pub get

4️⃣ Run the application
