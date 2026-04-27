# Inventory Tracker — CS 360 Mobile Architecture and Programming

## Portfolio Artifact

This repository contains the completed Android application developed throughout CS 360. The **Inventory Tracker** is a fully functional mobile app built in Android Studio using Java and SQLite.

---

## Reflection

### Requirements, Goals, and User Needs

The Inventory Tracker was designed to give small business owners, warehouse staff, and individual users a simple way to manage physical goods from their Android device. The core requirements included secure user authentication (login and registration backed by a SQLite database), full CRUD functionality for inventory items (create, read, update, delete), a grid-based display of all stored items, and an optional SMS notification system that alerts users when an item's stock drops to zero. The app was built to address the real-world need for a lightweight, offline-capable inventory tool that doesn't require a subscription or internet connection to function.

### Screens, Features, and User-Centered Design

The app includes four primary screens: a Login screen, a Registration screen, the main Inventory Grid screen, and an Add/Edit Item dialog. Each screen was designed with simplicity and clarity in mind. The login and registration flows use clear input validation with inline error messages so users know exactly what needs to be corrected. The inventory grid uses a two-column card layout powered by RecyclerView and GridLayoutManager, which lets users scan their inventory at a glance. Each card displays the item name, quantity (color-coded green, amber, or red based on stock level), and description, with dedicated edit and delete buttons. An empty-state message guides new users to add their first item. These design choices were successful because they minimize the number of taps required to complete any task and provide immediate visual feedback at every step.

### Coding Approach and Strategies

I approached the coding process incrementally, building one feature at a time and testing it before moving on. I started with the database layer (DatabaseHelper as a singleton with well-defined CRUD methods), then built the login and registration system on top of it, and finally implemented the inventory grid and SMS notification features. Key strategies included using the singleton pattern for the database helper to prevent connection leaks, implementing the ViewHolder pattern in the RecyclerView adapter for smooth scrolling performance, and separating concerns through an interface-based callback pattern (OnItemActionListener) so the adapter communicates with the activity without tight coupling. These strategies—incremental development, design patterns, and separation of concerns—are directly applicable to any future software project regardless of platform.

### Testing Process

I tested the app continuously using the Android Emulator throughout development. For the login system, I verified that valid credentials grant access, invalid credentials display an error, and new accounts persist across app restarts (confirming database persistence). For CRUD operations, I tested adding items, editing their names and quantities, deleting items with the confirmation dialog, and verifying that the grid refreshes correctly after each operation. For SMS notifications, I tested both permission paths: granting permission triggers an SMS alert when an item hits zero stock, and denying permission allows the app to continue functioning normally without crashing or displaying unwanted notifications. I also set breakpoints in onSensorChanged-style callback methods (onRequestPermissionsResult, onSensorChanged in the Module Six assignment) to inspect values at runtime. This testing process is important because it catches logic errors, edge cases, and permission-handling bugs that would otherwise surface as crashes for end users.

### Innovation and Overcoming Challenges

One area where I had to innovate was in handling the SMS permission gracefully. The challenge was ensuring that the app's core functionality remained completely intact regardless of the user's permission decision, while still providing value through notifications when permitted. I solved this by using a boolean flag (smsPermissionGranted) that gates the SMS-sending logic without affecting any other code path. The checkLowStockAlert method checks both the stock threshold and the permission flag before attempting to send, and wraps the SMS call in a try-catch to handle any unexpected failures. This defensive programming approach ensured that a single optional feature could never break the rest of the application.

### Demonstrated Knowledge and Success

I am most proud of the database layer (DatabaseHelper.java) and the way it integrates with the rest of the application. It demonstrates several important skills: proper use of SQLiteOpenHelper with versioned schema management, parameterized queries to prevent SQL injection, a singleton pattern to manage database connections efficiently, and a clean API that the activities consume without needing to know any SQL. The CRUD methods return meaningful values (row IDs, affected row counts, or boolean success flags) that allow calling code to provide appropriate user feedback. This component ties together database design, secure coding practices, and software architecture principles in a way that I can carry forward into future projects.

---

## Repository Contents

| File | Description |
|------|-------------|
| `InventoryApp.zip` | Complete Android Studio project (Java, XML layouts, SQLite database, SMS notifications) |
| `InventoryApp_LaunchPlan.docx` | App launch plan detailing description, supported versions, permissions, and monetization |
| `README.md` | This file — project overview and reflective journal |

---

## How to Run

1. Download and unzip `InventoryApp.zip`
2. Open the project folder in **Android Studio** (File → Open)
3. Allow Gradle to sync
4. Run on any emulator with **API 24+** (Android 7.0 Nougat or higher)
5. Create an account on the registration screen, then log in to begin managing inventory

## Built With

- **Language:** Java
- **IDE:** Android Studio
- **Database:** SQLite (via SQLiteOpenHelper)
- **UI:** Material Design Components, RecyclerView, CardView, CoordinatorLayout
- **Notifications:** Android SmsManager with runtime permission handling
