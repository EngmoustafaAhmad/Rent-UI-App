# 🏠 Rent UI App

A simple Flutter application that demonstrates a **rental UI design** for houses/apartments.  
This project is built for learning purposes and focuses on **clean UI, reusable widgets, and navigation** in Flutter.

---

## 📌 Features

- Home Screen with categories and suggestions.
- Details Screen for each house/apartment.
- Reusable widgets:
  - House Card
  - Search Field
  - Select Category
  - Suggestion List
- Simple **navigation** between screens.
- Organized project structure (`models`, `screens`, `widgets`).

---

## 📂 Project Structure

lib/
│ main.dart # Entry point of the app
│
├── models/
│ └── item_model.dart # Data model for houses/apartments
│
├── screens/
│ ├── home_screen.dart # Main UI with categories and list of houses
│ └── details_screen.dart # Details page for a selected item
│
└── widgets/
├── house_card.dart # Reusable card widget for houses
├── search_field.dart # Custom search bar
├── select_category.dart# Category selector widget
└── suggestionlist.dart # Horizontal scrollable list of suggestions

yaml
نسخ الكود

---

## 🚀 Getting Started

### Prerequisites

- Install [Flutter](https://flutter.dev/docs/get-started/install)
- Install [Dart](https://dart.dev/get-dart)

### Run the App

```bash
flutter pub get
flutter run


🎯 Learning Goals
This project helped in practicing:

Project structure in Flutter.

Using ListView.builder for dynamic lists.

Passing data between screens using Navigator.

Creating custom reusable widgets.

