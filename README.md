# Indian Recipe App with Firebase Integration

A complete Flutter Indian Recipe App with authentic Indian cuisine, modern UI design, state management using Provider, and real-time data storage with Firebase.

## Features

### Indian Recipe Management
- **Authentic Indian Recipes** with detailed information
- **Recipe Categories**: Vegetarian, Non-Veg, Dessert, Beverage
- **Search Functionality** to find recipes by name
- **Category Filtering**
- **Real-time Data** with Firebase Firestore

### Recipe Details
- **Full Recipe Information** including ingredients and steps
- **High-Quality Images**
- **Step-by-Step Instructions** 
- **Ingredient Lists** 

### Installation

1. **Clone or download the project**
   ```bash
   git clone https://github.com/bhartisahu09/Reciepe-App-Firebase-Integration
   cd recipe_app
   ```

2. **Install dependencies**
   ```bash
   flutter pub get
   ```

3. **Firebase Setup**
   - Create a Firebase project at [Firebase Console](https://console.firebase.google.com/)
   - Configure your app with Firebase using FlutterFire CLI:
     ```bash
     dart pub global activate flutterfire_cli
     flutterfire configure --project=your-firebase-project-id
     ```
   - Or manually update the `firebase_options.dart` file with your Firebase project details
   - Enable Firestore Database in the Firebase console

4. **Run the app**
   ```bash
   flutter run
   ```

## Screenshots

| Receipe | All Receipe | Filter Receipe | Receipe details |
|:---:|:---:|:---:|:---:|
|<img src="assets/screenshots/receipe.png" width="300"> | <img src="assets/screenshots/all_receipe.png" width="300"> | <img src="assets/screenshots/filter_item.png" width="300"> |  <img src="assets/screenshots/receipe_detail.png" width="300"> |


## Project Structure

```
lib/
├── models/
│   └── category_model.dart     # Category data model
│   └── recipe_model.dart     # Recipe data model
├── provider/
│   └── recipe_provider.dart  # State management
├── screens/
│   ├── home_screen.dart      # Main screen with recipe list
│   └── recipe_items.dart    # Recipe items card
│   ├── see_all_items.dart    # See all items screen
│   ├── recipe_detail_screen.dart # Recipe details
├── services/
│   ├── firebase_options.dart # Firebase configuration
└── main.dart                # App entry point
    └── main.dart  # App entry point with Provider setup

```

## Indian Recipe Categories

- **Vegetarian** (Green) - Plant-based Indian dishes
- **Non-Veg** (Red) - Meat and fish Indian curries  
- **Dessert** (Orange) - Traditional Indian sweets
- **Beverage** (Purple) - Hot and cold drinks

## Dependencies

- **provider** - State management

## Future Enhancements

- [ ] Add favorite recipes functionality
- [ ] Implement recipe sharing
- [ ] Add cooking timer feature
- [ ] Include nutritional information
- [ ] Add recipe ratings and reviews
- [ ] Implement offline storage
- [ ] Add regional Indian cuisine categories
- [ ] Include spice level indicators
- [ ] Add traditional cooking methods
- [ ] Include festival-specific recipes
