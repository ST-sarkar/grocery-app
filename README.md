# Grocery Shopping Android Application

An Android grocery-shopping application built with **Java** and **Firebase**. The app provides customer-facing shopping flows and administrator screens for managing grocery products and viewing orders.

## Features

### Customer
- Email/password authentication and registration using Firebase Authentication.
- Browse grocery categories and discounted products.
- View product details, descriptions, images, prices, and quantities.
- Add products to a personal cart.
- Access order history and order details.
- Manage account settings.

### Administrator
- Add grocery products with category, price, description, unit, quantity, and image.
- Upload product images to Firebase Storage.
- Edit product prices and delete products.
- View customer orders.

### Integrations
- **Firebase Authentication** for sign-in.
- **Firebase Realtime Database** for application data.
- **Firebase Storage** for product images.
- **Razorpay Checkout SDK** is included for payment integration.
- **Glide** for image loading.

## Technology Stack

| Area | Technologies |
| --- | --- |
| Language | Java |
| Platform | Android SDK |
| Authentication | Firebase Authentication |
| Database | Firebase Realtime Database |
| Image storage | Firebase Storage |
| Payments | Razorpay Checkout SDK |
| Image loading | Glide |
| UI | Android Views, Material Components, ConstraintLayout |
| Build | Gradle |

## Project Structure

The Android application source is organized under `app/src/main/`:

- `java/com/example/annusgroceries/` — activities and application logic.
- `Admin/` — administrator screens and product-management flows.
- `Model/` — data model classes.
- `adapter/` — RecyclerView adapters.
- `res/layout/` — screen layouts.
- `res/drawable/` — drawable resources.

## Requirements

- Android Studio
- Android SDK 34 (compile/target SDK configured in the project)
- Android 8.0 (API 26) or later
- A Firebase project configured for the app

The project is configured for Java 8 source and target compatibility.

## Run Locally

1. Clone this repository:

   ```bash
   git clone https://github.com/ST-sarkar/grocery-app.git
   ```

2. Open the cloned project in Android Studio.
3. Create or select your own Firebase project.
4. Register the Android application using the application ID `com.example.annusgroceries`.
5. Add your own `google-services.json` to the app module. Do not commit private credentials or production configuration.
6. Enable and configure Firebase Authentication, Realtime Database, and Firebase Storage. Apply secure Firebase Security Rules before using real user data.
7. Sync the Gradle project, then build and run it on an emulator or Android device.

## Security Notes

- Never commit passwords, service-account files, private keys, or payment secrets.
- Configure Firebase Security Rules so users can access only the data they are authorized to use.
- Enforce administrator authorization through trusted, server-side rules or backend logic; do not rely on credentials or role checks embedded in the Android client.
- Use Razorpay test credentials during development and follow Razorpay's current integration guidance before enabling live payments.

## Project Status

This repository contains an Android application project. Setup requires your own Firebase configuration and service settings. Features and integrations should be tested with those configurations before deployment.

## Developer

**Sushant Tambade**

- GitHub: [ST-sarkar](https://github.com/ST-sarkar)
- LinkedIn: [Sushant Tambade](https://linkedin.com/in/sushant-tambade-418983230)

---

If you find this project useful, feel free to explore the source code and share feedback.
