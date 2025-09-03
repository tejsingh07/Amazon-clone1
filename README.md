# Amazon Clone

## Project Overview
This is a full-stack e-commerce web application that replicates the core features of Amazon using React, Firebase, and Stripe. Users can browse products, add them to a shopping cart, authenticate, and securely make payments.

## Features
- User authentication with Firebase
- Product browsing and listing
- Shopping cart management
- Secure payment processing with Stripe
- Order history (if implemented)

## Project Structure and Explanation

### 1. `firebase.js`
Initializes Firebase services including Authentication and Firestore database. This file connects the app to Firebase backend.

### 2. `App.js`
The root React component that sets up routing between pages (Home, Checkout, Login, Payment) and manages user authentication state.

### 3. `StateProvider.js`
Implements global state management using React Context API to manage the shopping cart and user session across the app.

### 4. `Home.js`
Displays a list of products fetched from Firestore and renders individual `Product` components.

### 5. `Product.js`
Represents a single product with details like image, price, rating, and an "Add to Cart" button.

### 6. `Checkout.js`
Shows the shopping cart contents, allows users to modify quantities or remove items, and displays the subtotal.

### 7. `Payment.js`
Handles payment processing using Stripe’s API, including payment form and confirmation.

### 8. `Login.js`
Manages user sign-in and registration using Firebase Authentication.

## How It Works Together
- Users visit the app and browse products on the Home page.
- Products are fetched from Firestore and displayed.
- Users add products to their cart, which is managed globally.
- Users can log in or register to save their cart and orders.
- At checkout, users enter payment details via Stripe.
- Successful payments are recorded in Firestore as orders.

## How to Run the Project

1. Clone the repository:
   ```bash
   git clone https://github.com/tejsingh07/Amazon-Clone.git
   cd Amazon-Clone
