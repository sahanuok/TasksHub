# TasksHub

A React Native mobile application built with **Expo** and **TypeScript** for **Practical Tutorial 07 (Persistent Storage & Local Notifications)** — Department of Statistics & Computer Science, University of Kelaniya.

## Overview

**TasksHub** demonstrates how to persist user data locally on a mobile device, trigger immediate local notifications, navigate using hybrid file-based routing, and pick profile images from the device gallery.

## Key Features

- **Hybrid File-Based Navigation (Expo Router):**
  - **Bottom Tabs (`(tabs)/`):** Switches seamlessly between the **Dashboard** and **Profile** screens.
  - **Modal Stack (`add-task.tsx`):** Opens the **Add New Task** form as a modal screen over the tabs.
- **Persistent Local Storage (`AsyncStorage`):**
  - Stores, retrieves, and updates task lists (`tasks`) and student profile details (`studentProfile`) locally using `JSON.stringify()` and `JSON.parse()`.
  - Automatically refreshes the Dashboard task list on focus via `useFocusEffect`.
  - Includes a **Clear All Tasks** option to wipe all stored local data (`AsyncStorage.clear()`).
- **Local Device Notifications (`expo-notifications`):**
  - Triggers an immediate foreground notification whenever a new task is saved.
- **Profile Image Selection (`expo-image-picker`):**
  - Requests media library permissions and allows users to select and crop a square (`1:1`) avatar from their device gallery, saving the image URI persistently.

## Project Structure

```text
TasksHub/
├── Output_Screens/          # Output UI & Image Picker screenshots
├── src/
│   └── app/
│       ├── _layout.tsx      # Root Stack layout & foreground notification handler
│       ├── add-task.tsx     # Modal screen to add tasks & schedule notifications
│       └── (tabs)/
│           ├── _layout.tsx  # Bottom tab navigation with MaterialCommunityIcons
│           ├── index.tsx    # Dashboard screen displaying saved tasks
│           └── profile.tsx  # Profile screen with Image Picker & storage reset
├── package.json
└── README.md