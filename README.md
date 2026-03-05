[![Review Assignment Due Date](https://classroom.github.com/assets/deadline-readme-button-22041afd0340ce965d47ae6ef1cefeee28c7c493a6346c4f15d667ab976d596c.svg)](https://classroom.github.com/a/sOmAbdNv)
# Class 5 — Activity Lifecycle and ViewModel in Depth

This repository is your **private submission** for Class 5.

## Instructions

- Answer all questions in `answers.md`
- Complete this task:

### 1. Before you begin

Dessert Clicker works with inline state and data. In this exercise, you will remove the inline state, data, and logic out of the MainActivity and move it to a `ViewModel`.

Abstracting app logic away from the view and into a ViewModel is a modern practice for Android development. This practice offers the following benefits:

- The code becomes more readable for other developers.
- The code becomes more testable.
- Multiple developers can work simultaneously on an app without interfering with other developers' work.

### 2. Set up dependencies

Add the following dependency to the `app/build.gradle.kts` file:

```kotlin
dependencies {
    implementation("androidx.lifecycle:lifecycle-viewmodel-compose:2.10.0")
}
```

### 3. Create a UI state class

Currently, the `DessertClickerApp()` composable in the `MainActivity` contains the data and state that drive the UI.

Create a data class that holds all the necessary data for the UI. The data within this class replaces the data that the `DessertClickerApp()` composable currently manages.

### 4. Create a ViewModel

Create a `ViewModel` class using the Jetpack ViewModel component. You use the ViewModel to manage the UI state.

### 5. Relocate the app logic and data to the ViewModel

Relocate the logic from the `MainActivity` to the ViewModel and make the UI state data accessible using the UI state class you created. Delete all the data and state management logic from `MainActivity`.

Try to approach this task on your own. If necessary, refer to the [ViewModel and State in Compose](https://developer.android.com/codelabs/basic-android-kotlin-compose-viewmodel-and-state?authuser=1) codelab from Google that was used for this class for guidance.

### 6. Call the ViewModel

Use the data and methods that the ViewModel provides to drive the UI in the `MainActivity`.

## Submission

Push your changes before the deadline.
