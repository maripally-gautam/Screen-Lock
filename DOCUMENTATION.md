# 📱 Screen Lock — Complete Android App Documentation

> **Author:** Gautam Maripally  
> **GitHub:** [github.com/maripally-gautam/Screen-Lock](https://github.com/maripally-gautam/Screen-Lock)  
> **Package:** `com.screen.lock`  
> **Date:** February 25, 2026

---

## 📑 Table of Contents

1. [What Is This App?](#1-what-is-this-app)
2. [How Does It Work? (Simple Explanation)](#2-how-does-it-work-simple-explanation)
3. [What Is Android App Development?](#3-what-is-android-app-development)
4. [Prerequisites — What You Need Before Starting](#4-prerequisites--what-you-need-before-starting)
5. [Project Folder Structure — Every File Explained](#5-project-folder-structure--every-file-explained)
6. [Understanding the Build System (Gradle)](#6-understanding-the-build-system-gradle)
7. [The AndroidManifest.xml — The App's ID Card](#7-the-androidmanifestxml--the-apps-id-card)
8. [Source Code — Deep Dive Into Every File](#8-source-code--deep-dive-into-every-file)
9. [Resource Files — Icons, Colors, Strings, Themes](#9-resource-files--icons-colors-strings-themes)
10. [App Icon — How Adaptive Icons Work](#10-app-icon--how-adaptive-icons-work)
11. [How Android Locks the Screen — Two Methods](#11-how-android-locks-the-screen--two-methods)
12. [Building the APK — From Code to Installable App](#12-building-the-apk--from-code-to-installable-app)
13. [Installing the APK on Your Phone](#13-installing-the-apk-on-your-phone)
14. [ADB (Android Debug Bridge) — All Commands Explained](#14-adb-android-debug-bridge--all-commands-explained)
15. [Git & GitHub — Version Control Explained](#15-git--github--version-control-explained)
16. [Troubleshooting — Common Problems & Fixes](#16-troubleshooting--common-problems--fixes)
17. [How to Modify This App](#17-how-to-modify-this-app)
18. [Publishing to Google Play Store](#18-publishing-to-google-play-store)
19. [Uninstalling the App](#19-uninstalling-the-app)
20. [Glossary — Key Terms Explained](#20-glossary--key-terms-explained)

---

## 1. What Is This App?

**Screen Lock** is a minimal Android app that does exactly **one thing**: when you tap its icon, your phone's screen turns off and locks — exactly like pressing the physical power button.

### Key Features
- ✅ **No UI** — No screens, no windows, no pop-ups
- ✅ **Instant lock** — Screen turns off the moment you tap
- ✅ **Biometric-friendly** — Fingerprint, face unlock, PIN, pattern all work normally after locking
- ✅ **No background processes** — Uses zero battery
- ✅ **No ads, no data collection, no internet** — Completely private
- ✅ **Tiny size** — Only ~3 MB

### Why Would Someone Want This?
- Your **power button is broken** or hard to reach
- You want a **one-tap lock** widget on your home screen
- You prefer **software solutions** over physical buttons
- Your **power button is on the top** of the phone (hard to reach with one hand)

---

## 2. How Does It Work? (Simple Explanation)

Here's the flow in plain English:

```
You tap the "Screen Lock" icon
      ↓
Android launches MainActivity
      ↓
MainActivity has NO screen (Theme.NoDisplay)
      ↓
Is the Accessibility Service enabled?
  ├── YES → Call lockScreen() → Screen turns off → App closes
  └── NO  → Show toast message → Open Accessibility Settings
              ↓
        User enables the service (one-time)
              ↓
        Next time they tap → Screen locks instantly
```

The app uses Android's built-in `GLOBAL_ACTION_LOCK_SCREEN` action (available on Android 9+), which behaves **exactly like pressing the power button**. This means all your unlock methods (fingerprint, face, PIN, pattern) work perfectly.

---

## 3. What Is Android App Development?

### The Basics

An **Android app** is a software application that runs on devices using the Android operating system (phones, tablets, TVs, watches). Android is made by Google and is the most popular mobile OS in the world.

### Programming Languages Used

| Language | Purpose |
|----------|---------|
| **Kotlin** | Primary language for Android (used in this app) |
| **Java** | Older language, still widely used |
| **XML** | Used for layouts, configs, and resources |
| **Groovy** | Used in Gradle build scripts |

### What Is Kotlin?

Kotlin is a modern programming language developed by JetBrains. Google officially recommends Kotlin for Android development. It's:
- Concise (less code than Java)
- Safe (prevents null pointer crashes)
- Fully compatible with Java
- Easy to learn

### What Is Android Studio?

**Android Studio** is the official IDE (Integrated Development Environment) for building Android apps. It provides:
- Code editor with auto-complete
- Visual layout editor
- Emulator to test apps on your computer
- Build tools to create APK files
- Debugger to find and fix bugs

---

## 4. Prerequisites — What You Need Before Starting

### Software Required

| Software | What It Does | Download Link |
|----------|-------------|---------------|
| **Android Studio** | IDE for writing code | [developer.android.com/studio](https://developer.android.com/studio) |
| **Android SDK** | Libraries and tools to build apps | Comes with Android Studio |
| **Java JDK (17+)** | Runtime for Kotlin/Java compilation | [adoptium.net](https://adoptium.net) |
| **Git** | Version control system | [git-scm.com](https://git-scm.com) |
| **ADB** | Command-line tool to install apps via USB | Comes with Android SDK |

### Hardware Required

- A **computer** (Windows, Mac, or Linux)
- An **Android phone** (for testing) — or you can use the Android Emulator
- A **USB cable** (if installing via ADB)

### Phone Setup for Development

1. Go to **Settings → About Phone**
2. Tap **Build Number** 7 times → "You are now a developer!"
3. Go back → **Settings → Developer Options**
4. Enable **USB Debugging**
5. Connect your phone via USB
6. When prompted, tap **"Allow USB Debugging"** on your phone

---

## 5. Project Folder Structure — Every File Explained

Here is the complete folder structure of the project, with a description of every single file:

```
Screen Lock/                          ← Root project folder
├── .gitignore                        ← Tells Git which files to ignore
├── build.gradle                      ← Root build configuration (plugins)
├── settings.gradle                   ← Defines which modules exist
├── gradle.properties                 ← Global Gradle settings
├── local.properties                  ← YOUR local SDK path (not on GitHub)
│
├── gradle/
│   └── wrapper/
│       ├── gradle-wrapper.jar        ← Gradle bootstrap (downloads Gradle)
│       └── gradle-wrapper.properties ← Specifies Gradle version to use
│
├── gradlew                           ← Gradle wrapper script (Linux/Mac)
├── gradlew.bat                       ← Gradle wrapper script (Windows)
│
└── app/                              ← The actual app module
    ├── build.gradle                  ← App-level build config
    ├── proguard-rules.pro            ← Code obfuscation rules
    │
    └── src/
        └── main/
            ├── AndroidManifest.xml   ← App's identity & permissions
            │
            ├── java/com/screen/lock/ ← Source code (Kotlin files)
            │   ├── MainActivity.kt
            │   ├── MyDeviceAdminReceiver.kt
            │   └── ScreenLockAccessibilityService.kt
            │
            └── res/                  ← Resources (non-code files)
                ├── drawable/
                │   ├── ic_launcher_foreground.xml  ← Lock icon (white)
                │   └── ic_launcher_background.xml  ← Dark background
                ├── mipmap-anydpi-v26/
                │   ├── ic_launcher.xml             ← Adaptive icon def
                │   └── ic_launcher_round.xml       ← Round icon def
                ├── values/
                │   ├── strings.xml                 ← Text strings
                │   ├── colors.xml                  ← Color definitions
                │   └── themes.xml                  ← App theme
                └── xml/
                    ├── device_admin_receiver.xml         ← Admin policy
                    └── accessibility_service_config.xml  ← Service config
```

### What Each Folder Means

| Folder | Purpose |
|--------|---------|
| `gradle/wrapper/` | Contains the Gradle wrapper — ensures everyone uses the same Gradle version |
| `app/` | The main module containing all app code and resources |
| `app/src/main/` | The main source set (where all production code lives) |
| `app/src/main/java/` | Source code folder (despite saying "java", it holds Kotlin files too) |
| `app/src/main/res/` | Resources — icons, strings, colors, XML configs |
| `app/src/main/res/drawable/` | Vector graphics and drawable images |
| `app/src/main/res/mipmap-*/` | App launcher icons (different sizes/formats) |
| `app/src/main/res/values/` | Value resources (strings, colors, themes) |
| `app/src/main/res/xml/` | XML configuration files for system features |

---

## 6. Understanding the Build System (Gradle)

### What Is Gradle?

**Gradle** is the build system used by Android. Think of it as a robot that:
1. Takes your source code (`.kt` files)
2. Compiles it into machine-readable code
3. Packages it with resources (icons, strings)
4. Signs it with a certificate
5. Outputs an `.apk` file you can install

### Root `build.gradle` (Project Level)

```groovy
// Top-level build file where you can add configuration options common to all sub-projects/modules.
plugins {
    id 'com.android.application' version '8.2.0' apply false
    id 'org.jetbrains.kotlin.android' version '1.9.22' apply false
}
```

**Line-by-line explanation:**
- `plugins { }` — Declares what tools (plugins) this project uses
- `com.android.application` — The Android build plugin (without this, Gradle wouldn't know how to build an Android app)
- `version '8.2.0'` — Version of the Android Gradle Plugin (AGP)
- `org.jetbrains.kotlin.android` — Kotlin support plugin
- `apply false` — These are declared here but applied in the `app/build.gradle` (this is a multi-module approach)

### App `build.gradle` (Module Level)

```groovy
plugins {
    id 'com.android.application'       // This IS an Android app (not a library)
    id 'org.jetbrains.kotlin.android'  // Enable Kotlin
}

android {
    namespace 'com.screen.lock'   // Unique identifier for code generation
    compileSdk 34                 // Which Android version to compile against (Android 14)

    defaultConfig {
        applicationId "com.screen.lock"   // Unique ID on Google Play Store
        minSdk 21                         // Minimum Android version (Android 5.0 Lollipop)
        targetSdk 34                      // Target Android version (Android 14)
        versionCode 1                     // Internal version number (increment for updates)
        versionName "1.0"                 // User-facing version string
    }

    buildTypes {
        release {
            minifyEnabled true            // Shrink and obfuscate code in release builds
            shrinkResources true          // Remove unused resources
            proguardFiles ...             // Rules for code obfuscation
        }
    }

    compileOptions {
        sourceCompatibility JavaVersion.VERSION_1_8   // Java 8 bytecode
        targetCompatibility JavaVersion.VERSION_1_8
    }

    kotlinOptions {
        jvmTarget = '1.8'   // Kotlin compiles to Java 8 bytecode
    }
}

dependencies {
    implementation 'androidx.appcompat:appcompat:1.6.1'  // AndroidX compatibility library
}
```

**Key terms explained:**

| Term | Meaning |
|------|---------|
| `compileSdk 34` | Your app is compiled using Android 14's APIs. This doesn't restrict which devices can run it. |
| `minSdk 21` | The oldest Android version your app supports (Android 5.0). Devices running older versions can't install it. |
| `targetSdk 34` | Tells Android "I've tested my app on Android 14 and it follows its behavior rules." |
| `applicationId` | A globally unique identifier. No two apps on Google Play can have the same one. |
| `versionCode` | An integer that increases with each update. Google Play uses this to know which version is newer. |
| `versionName` | The version shown to users (e.g., "1.0", "2.3.1"). |
| `minifyEnabled` | When `true`, Gradle runs ProGuard/R8 to shrink and obfuscate the code (smaller APK, harder to reverse-engineer). |
| `dependencies` | External libraries your app uses. `appcompat` provides backward-compatible Android features. |

### `settings.gradle`

```groovy
pluginManagement {
    repositories {
        google()              // Google's Maven repository (Android libraries)
        mavenCentral()        // Central Maven repository (general Java/Kotlin libraries)
        gradlePluginPortal()  // Gradle plugins repository
    }
}
dependencyResolutionManagement {
    repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
    repositories {
        google()
        mavenCentral()
    }
}

rootProject.name = "Screen Lock"   // Project name
include ':app'                      // Include the "app" module
```

**What are repositories?** Think of them as online stores where Gradle downloads libraries from. `google()` has all Android-specific libraries, `mavenCentral()` has general Java/Kotlin libraries.

### `gradle.properties`

```properties
org.gradle.jvmargs=-Xmx2048m -Dfile.encoding=UTF-8   # Give Gradle 2GB of RAM
android.useAndroidX=true                                # Use modern AndroidX libraries
kotlin.code.style=official                              # Follow official Kotlin style
android.nonTransitiveRClass=true                        # Optimize resource references
```

### `gradle-wrapper.properties`

```properties
distributionUrl=https\://services.gradle.org/distributions/gradle-8.2-bin.zip
```

This tells the Gradle Wrapper which version of Gradle to download and use. The **Gradle Wrapper** (`gradlew` / `gradlew.bat`) is a script that automatically downloads the correct Gradle version, so every developer on the team uses the exact same build tool.

### `proguard-rules.pro`

```
# Keep DeviceAdminReceiver
-keep class com.screen.lock.MyDeviceAdminReceiver { *; }
```

**ProGuard/R8** is a code optimizer that removes unused code and renames classes/methods to short names (obfuscation). This rule says: "Don't rename or remove `MyDeviceAdminReceiver`" — because Android's system needs to find it by its full name.

---

## 7. The AndroidManifest.xml — The App's ID Card

The `AndroidManifest.xml` is the **most important file** in any Android app. It tells the Android operating system everything about your app:

```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools">

    <application
        android:allowBackup="false"
        android:icon="@mipmap/ic_launcher"
        android:roundIcon="@mipmap/ic_launcher_round"
        android:label="@string/app_name"
        android:supportsRtl="true"
        android:theme="@style/Theme.ScreenLock"
        tools:targetApi="31">

        <!-- Main Activity -->
        <activity
            android:name=".MainActivity"
            android:exported="true"
            android:theme="@android:style/Theme.NoDisplay"
            android:excludeFromRecents="true"
            android:taskAffinity="">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>

        <!-- Accessibility Service -->
        <service
            android:name=".ScreenLockAccessibilityService"
            android:exported="true"
            android:permission="android.permission.BIND_ACCESSIBILITY_SERVICE">
            <intent-filter>
                <action android:name="android.accessibilityservice.AccessibilityService" />
            </intent-filter>
            <meta-data
                android:name="android.accessibilityservice"
                android:resource="@xml/accessibility_service_config" />
        </service>

        <!-- Device Admin Receiver (fallback) -->
        <receiver
            android:name=".MyDeviceAdminReceiver"
            android:exported="true"
            android:permission="android.permission.BIND_DEVICE_ADMIN">
            <meta-data
                android:name="android.app.device_admin"
                android:resource="@xml/device_admin_receiver" />
            <intent-filter>
                <action android:name="android.app.action.DEVICE_ADMIN_ENABLED" />
            </intent-filter>
        </receiver>

    </application>
</manifest>
```

### Every Attribute Explained

| Attribute | What It Does |
|-----------|-------------|
| `android:allowBackup="false"` | Prevents Android from backing up app data (nothing to back up anyway) |
| `android:icon` / `android:roundIcon` | The app icon shown in the launcher |
| `android:label` | The app name shown below the icon ("Screen Lock") |
| `android:supportsRtl="true"` | Supports right-to-left languages (Arabic, Hebrew) |
| `android:theme` | The visual theme applied to the entire app |
| `android:exported="true"` | Other apps/the system can launch this component |
| `android:theme="@android:style/Theme.NoDisplay"` | **Critical!** This makes the activity invisible — no screen is shown |
| `android:excludeFromRecents="true"` | Hides the app from the "Recent Apps" list |
| `android:taskAffinity=""` | Prevents the app from grouping with other tasks in Recent Apps |

### What Are Intent Filters?

An **Intent Filter** tells Android what this component can do:

```xml
<intent-filter>
    <action android:name="android.intent.action.MAIN" />
    <category android:name="android.intent.category.LAUNCHER" />
</intent-filter>
```

- `action.MAIN` — This is the main entry point of the app
- `category.LAUNCHER` — Show this app in the device's app launcher (home screen drawer)

Without this intent filter, the app would be installed but would have **no icon** — you couldn't open it.

### What Are Permissions?

```xml
android:permission="android.permission.BIND_ACCESSIBILITY_SERVICE"
android:permission="android.permission.BIND_DEVICE_ADMIN"
```

These are **system-level permissions** that protect these components. Only the Android system itself can bind to (connect to) these services. This prevents other malicious apps from controlling your accessibility service or device admin.

---

## 8. Source Code — Deep Dive Into Every File

### 8.1 `MainActivity.kt` — The Entry Point

This is the file that runs when you tap the app icon.

```kotlin
package com.screen.lock

import android.app.Activity
import android.app.admin.DevicePolicyManager
import android.content.ComponentName
import android.content.Context
import android.content.Intent
import android.os.Build
import android.os.Bundle
import android.provider.Settings
import android.widget.Toast

class MainActivity : Activity() {

    companion object {
        private const val REQUEST_CODE_ENABLE_ADMIN = 1
    }

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.P) {
            // Android 9+ — use Accessibility Service
            if (ScreenLockAccessibilityService.isRunning()) {
                ScreenLockAccessibilityService.lockScreen()
                finish()
            } else {
                Toast.makeText(
                    this,
                    "Please enable \"Screen Lock\" in Accessibility settings",
                    Toast.LENGTH_LONG
                ).show()
                val intent = Intent(Settings.ACTION_ACCESSIBILITY_SETTINGS)
                intent.addFlags(Intent.FLAG_ACTIVITY_NEW_TASK)
                startActivity(intent)
                finish()
            }
        } else {
            // Android 8 and below — use Device Admin
            val devicePolicyManager =
                getSystemService(Context.DEVICE_POLICY_SERVICE) as DevicePolicyManager
            val componentName = ComponentName(this, MyDeviceAdminReceiver::class.java)

            if (devicePolicyManager.isAdminActive(componentName)) {
                devicePolicyManager.lockNow()
                finish()
            } else {
                val intent = Intent(DevicePolicyManager.ACTION_ADD_DEVICE_ADMIN).apply {
                    putExtra(DevicePolicyManager.EXTRA_DEVICE_ADMIN, componentName)
                    putExtra(
                        DevicePolicyManager.EXTRA_ADD_EXPLANATION,
                        getString(R.string.admin_explanation)
                    )
                }
                startActivityForResult(intent, REQUEST_CODE_ENABLE_ADMIN)
            }
        }
    }

    @Deprecated("Deprecated in Java")
    override fun onActivityResult(requestCode: Int, resultCode: Int, data: Intent?) {
        super.onActivityResult(requestCode, resultCode, data)
        if (requestCode == REQUEST_CODE_ENABLE_ADMIN) {
            if (resultCode == RESULT_OK) {
                val devicePolicyManager =
                    getSystemService(Context.DEVICE_POLICY_SERVICE) as DevicePolicyManager
                devicePolicyManager.lockNow()
            }
            finish()
        }
    }
}
```

#### Line-by-Line Explanation

| Line(s) | What It Does |
|---------|-------------|
| `package com.screen.lock` | Declares which package this class belongs to |
| `import ...` | Imports Android classes we need to use |
| `class MainActivity : Activity()` | Creates a class that extends Android's `Activity`. An Activity is a single screen in an app. Since we use `Theme.NoDisplay`, no screen is actually shown. |
| `companion object { ... }` | Kotlin's way of creating static constants (shared across all instances) |
| `REQUEST_CODE_ENABLE_ADMIN = 1` | A number we use to identify the "enable admin" request when it comes back |
| `override fun onCreate(...)` | Called by Android when the activity is created. This is the app's starting point. |
| `Build.VERSION.SDK_INT >= Build.VERSION_CODES.P` | Checks if the device runs Android 9 (Pie) or higher |
| `ScreenLockAccessibilityService.isRunning()` | Checks if our accessibility service is currently active |
| `ScreenLockAccessibilityService.lockScreen()` | Tells the service to lock the screen |
| `finish()` | Closes the activity immediately (no visible UI) |
| `Toast.makeText(...)` | Shows a brief popup message at the bottom of the screen |
| `Settings.ACTION_ACCESSIBILITY_SETTINGS` | Opens the phone's Accessibility Settings page |
| `DevicePolicyManager` | Android's system service for device management features |
| `isAdminActive(componentName)` | Checks if our app has been granted Device Admin permission |
| `lockNow()` | Immediately locks the screen (Device Admin method) |
| `startActivityForResult(...)` | Launches an activity and waits for a result (the admin enable prompt) |
| `onActivityResult(...)` | Called when the admin enable prompt returns |

#### What Is `Activity`?

An **Activity** is the fundamental building block of an Android app's user interface. Each activity represents a single screen. However, in our app, we use `Theme.NoDisplay` which means the activity exists logically but shows **nothing on screen**.

#### What Is `finish()`?

`finish()` destroys the current activity and removes it from memory. Since our app doesn't need to stay open, we call `finish()` immediately after locking the screen.

---

### 8.2 `ScreenLockAccessibilityService.kt` — The Lock Mechanism

This is the service that actually locks the screen on Android 9+.

```kotlin
package com.screen.lock

import android.accessibilityservice.AccessibilityService
import android.accessibilityservice.AccessibilityServiceInfo
import android.os.Build
import android.view.accessibility.AccessibilityEvent

class ScreenLockAccessibilityService : AccessibilityService() {

    companion object {
        private var instance: ScreenLockAccessibilityService? = null

        fun isRunning(): Boolean = instance != null

        fun lockScreen(): Boolean {
            if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.P) {
                return instance?.performGlobalAction(GLOBAL_ACTION_LOCK_SCREEN) ?: false
            }
            return false
        }
    }

    override fun onServiceConnected() {
        super.onServiceConnected()
        instance = this

        val info = AccessibilityServiceInfo()
        info.eventTypes = 0
        info.feedbackType = AccessibilityServiceInfo.FEEDBACK_GENERIC
        info.notificationTimeout = 0
        serviceInfo = info
    }

    override fun onAccessibilityEvent(event: AccessibilityEvent?) {
        // Not used
    }

    override fun onInterrupt() {
        // Not used
    }

    override fun onDestroy() {
        instance = null
        super.onDestroy()
    }
}
```

#### Key Concepts Explained

**What is an Accessibility Service?**

An `AccessibilityService` is an Android background service originally designed to help people with disabilities (screen readers, voice control, etc.). It has special powers, including:
- Reading what's on screen
- Performing global actions (like pressing buttons)
- Receiving system events

We use it ONLY for one thing: `performGlobalAction(GLOBAL_ACTION_LOCK_SCREEN)` — which is equivalent to pressing the power button.

**What is `GLOBAL_ACTION_LOCK_SCREEN`?**

Added in Android 9 (API 28), this global action tells Android to lock the screen — exactly as if you pressed the physical power button. Unlike `DevicePolicyManager.lockNow()`, this approach:
- ✅ Allows fingerprint unlock
- ✅ Allows face unlock
- ✅ Allows PIN/pattern unlock
- ✅ Doesn't show "Locked by Device Admin"

**What is the Singleton pattern (`companion object`)?**

The `companion object` stores a reference to the running service instance. This lets `MainActivity` check if the service is running and call `lockScreen()` without needing complex inter-process communication.

```kotlin
private var instance: ScreenLockAccessibilityService? = null
```
- When the service starts → `instance = this`
- When the service stops → `instance = null`
- `isRunning()` just checks if `instance` is not null

**Why `eventTypes = 0`?**

Setting `eventTypes = 0` means we don't want to receive ANY accessibility events. Normal accessibility services listen for events like "window opened", "text changed", etc. We don't need any of that — we only use the global action capability. This is important for:
- **Privacy** — we don't observe anything on screen
- **Performance** — no unnecessary event processing

---

### 8.3 `MyDeviceAdminReceiver.kt` — Fallback for Older Phones

```kotlin
package com.screen.lock

import android.app.admin.DeviceAdminReceiver
import android.content.Context
import android.content.Intent

class MyDeviceAdminReceiver : DeviceAdminReceiver() {

    override fun onEnabled(context: Context, intent: Intent) {
        super.onEnabled(context, intent)
    }

    override fun onDisabled(context: Context, intent: Intent) {
        super.onDisabled(context, intent)
    }
}
```

**What is a Device Admin Receiver?**

A `DeviceAdminReceiver` is a special Android component that allows apps to perform device management tasks (lock screen, set password policy, wipe device, etc.). 

This file is **required** for the Device Admin API to work. Android's system looks for a registered `DeviceAdminReceiver` to verify your app is authorized to perform admin actions.

- `onEnabled()` — Called when the user grants Device Admin permission
- `onDisabled()` — Called when the user revokes Device Admin permission

Both are empty because we don't need to do anything special — we just need the permission to exist.

> **Note:** This is a fallback for Android 8 (Oreo) and below. On Android 9+, we use the Accessibility Service instead because `DevicePolicyManager.lockNow()` blocks biometric unlock.

---

## 9. Resource Files — Icons, Colors, Strings, Themes

### What Are Resources?

In Android, **resources** are non-code files (images, text, colors, layouts) stored in the `res/` folder. Android provides a resource system that:
- Supports **multiple languages** (different `strings.xml` for each language)
- Supports **multiple screen sizes** (different icons for each density)
- Separates content from code (easier to maintain)

### `strings.xml` — All Text in the App

```xml
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <string name="app_name">Screen Lock</string>
    <string name="admin_explanation">Screen Lock needs Device Admin permission to lock 
        your screen when you tap the app icon.</string>
    <string name="admin_description">Allows Screen Lock to lock your device screen 
        instantly.</string>
    <string name="accessibility_description">Screen Lock uses this service to lock your 
        screen instantly when you tap the app icon. Works just like pressing the power 
        button — fingerprint, face unlock, and PIN all work normally.</string>
</resources>
```

| String | Where It's Used |
|--------|----------------|
| `app_name` | Below the app icon, in Settings |
| `admin_explanation` | Shown in the Device Admin activation prompt |
| `admin_description` | Shown in Device Admin settings |
| `accessibility_description` | Shown in Accessibility settings next to the service toggle |

**Why put text in `strings.xml` instead of in code?**
1. **Translation** — You can add a `res/values-hi/strings.xml` for Hindi, `res/values-es/strings.xml` for Spanish, etc.
2. **Reuse** — Use the same string in multiple places
3. **Best practice** — Android Studio warns you if you hardcode strings

### `colors.xml` — Color Definitions

```xml
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <color name="dark_bg">#FF1A1A2E</color>
    <color name="white">#FFFFFFFF</color>
</resources>
```

**Color format:** `#AARRGGBB`
- `AA` = Alpha (transparency): `FF` = fully opaque
- `RR` = Red: `1A` = very dark
- `GG` = Green: `1A` = very dark
- `BB` = Blue: `2E` = slightly blue

So `#FF1A1A2E` is a **very dark navy blue** — used as the icon background.

### `themes.xml` — App Theme

```xml
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <style name="Theme.ScreenLock" parent="Theme.AppCompat.DayNight.NoActionBar" />
</resources>
```

This defines the app's visual theme. `DayNight.NoActionBar` means:
- Supports both light and dark mode automatically
- No title/action bar at the top

However, since our `MainActivity` uses `Theme.NoDisplay`, this theme is mainly for the app's entry in the system (Settings, etc.).

### `device_admin_receiver.xml` — Admin Policy

```xml
<?xml version="1.0" encoding="utf-8"?>
<device-admin xmlns:android="http://schemas.android.com/apk/res/android">
    <uses-policies>
        <force-lock />
    </uses-policies>
</device-admin>
```

This declares the **minimum permissions** the Device Admin needs. `<force-lock />` means "I only need the ability to lock the screen" — no password resetting, no data wiping, no camera disabling.

### `accessibility_service_config.xml` — Service Config

```xml
<?xml version="1.0" encoding="utf-8"?>
<accessibility-service xmlns:android="http://schemas.android.com/apk/res/android"
    android:description="@string/accessibility_description"
    android:accessibilityEventTypes="typeWindowStateChanged"
    android:accessibilityFeedbackType="feedbackGeneric"
    android:canPerformGestures="false"
    android:canRetrieveWindowContent="false"
    android:notificationTimeout="0" />
```

| Attribute | What It Does |
|-----------|-------------|
| `description` | Explanation shown to user in Accessibility Settings |
| `accessibilityEventTypes` | Which events to listen for (minimal) |
| `feedbackType` | Type of feedback provided (generic) |
| `canPerformGestures="false"` | Can't simulate touches (we don't need this) |
| `canRetrieveWindowContent="false"` | Can't read what's on screen (privacy!) |
| `notificationTimeout="0"` | No delay for notifications |

> The `canRetrieveWindowContent="false"` is important — it explicitly declares that our app **cannot and does not** read anything on your screen. It only uses the global lock action.

---

## 10. App Icon — How Adaptive Icons Work

### What Are Adaptive Icons?

Starting with Android 8.0 (Oreo, API 26), Android introduced **Adaptive Icons**. Instead of a single image, the icon is made of **two layers**:

```
┌──────────────────────┐
│   Background Layer   │  ← Dark navy blue (#1A1A2E)
│  ┌────────────────┐  │
│  │ Foreground Layer│  │  ← White lock symbol
│  └────────────────┘  │
└──────────────────────┘
```

The Android launcher can then apply different **masks** (shapes) to the icon:
- Circle (Pixel phones)
- Rounded square (Samsung)
- Squircle (other brands)
- Teardrop shape

### Our Icon Files

**Background** (`ic_launcher_background.xml`):
```xml
<vector ...>
    <path android:fillColor="#1A1A2E"
          android:pathData="M0,0h108v108h-108z" />
</vector>
```
A solid dark navy rectangle filling the entire 108×108dp canvas.

**Foreground** (`ic_launcher_foreground.xml`):
```xml
<vector ...>
    <!-- Lock body (rounded rectangle) -->
    <path android:fillColor="#FFFFFF"
          android:pathData="M38,52 L70,52 Q74,52 74,56 L74,78 Q74,82 70,82 ..." />
    
    <!-- Lock shackle (U-shape) -->
    <path android:strokeColor="#FFFFFF" android:strokeWidth="5"
          android:pathData="M42,52 L42,40 Q42,28 54,28 Q66,28 66,40 L66,52" />
    
    <!-- Keyhole -->
    <path android:fillColor="#1A1A2E" android:pathData="M54,63 m-4,0 a4,4 ..." />
    <path android:fillColor="#1A1A2E" android:pathData="M52.5,66 ..." />
</vector>
```

This draws a white padlock with:
- A rounded rectangular body
- A U-shaped shackle on top
- A keyhole in the center (circle + line)

**Adaptive Icon Definition** (`ic_launcher.xml`):
```xml
<adaptive-icon>
    <background android:drawable="@drawable/ic_launcher_background" />
    <foreground android:drawable="@drawable/ic_launcher_foreground" />
</adaptive-icon>
```

This tells Android: "Use the background layer and foreground layer together to create my icon."

### Why 108dp?

Adaptive icons use a 108×108dp canvas, but only the inner 72×72dp is guaranteed to be visible (the safe zone). The outer area is used for visual effects like parallax when you move your phone.

---

## 11. How Android Locks the Screen — Two Methods

### Method 1: Accessibility Service (Android 9+) ✅ RECOMMENDED

```kotlin
performGlobalAction(GLOBAL_ACTION_LOCK_SCREEN)
```

| Aspect | Detail |
|--------|--------|
| **Minimum Android** | 9.0 (Pie, API 28) |
| **Permission** | Accessibility Service |
| **Behavior** | Identical to pressing the power button |
| **Fingerprint unlock** | ✅ Works |
| **Face unlock** | ✅ Works |
| **PIN/Pattern** | ✅ Works |
| **Setup** | Enable in Accessibility Settings (one-time) |
| **Battery impact** | Zero (service sits idle) |

### Method 2: Device Admin (Android 5–8) ⚠️ FALLBACK

```kotlin
devicePolicyManager.lockNow()
```

| Aspect | Detail |
|--------|--------|
| **Minimum Android** | 5.0 (Lollipop, API 21) |
| **Permission** | Device Admin |
| **Behavior** | Administrative lock |
| **Fingerprint unlock** | ❌ May not work (shows "Locked by admin") |
| **Face unlock** | ❌ May not work |
| **PIN/Pattern** | ✅ Works |
| **Setup** | Grant Device Admin permission (one-time) |
| **Battery impact** | Zero |

### Why Two Methods?

The Accessibility Service method (`GLOBAL_ACTION_LOCK_SCREEN`) was only added in Android 9. For older phones (Android 5–8), we fall back to the Device Admin method. The app automatically detects which method to use:

```kotlin
if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.P) {
    // Android 9+ → Accessibility Service
} else {
    // Android 5-8 → Device Admin
}
```

Since most phones today run Android 9 or newer, the Accessibility Service method is what most users will experience.

---

## 12. Building the APK — From Code to Installable App

### What Is an APK?

**APK** stands for **Android Package Kit**. It's a compressed file (like a `.zip`) that contains everything needed to install an app:
- Compiled code (`.dex` files)
- Resources (icons, strings, etc.)
- `AndroidManifest.xml`
- Digital signature (proves the app wasn't tampered with)

### Debug APK vs Release APK

| Type | Purpose | Signed With | Size | Obfuscated |
|------|---------|------------|------|-----------|
| **Debug** | Testing during development | Auto-generated debug key | Larger | No |
| **Release** | Publishing to users/Play Store | Your private keystore | Smaller | Yes |

### How to Build (Command Line)

```bash
# Navigate to the project folder
cd "c:\Users\marip\Downloads\Screen Lock"

# Build a debug APK
.\gradlew.bat assembleDebug --no-daemon

# The APK will be at:
# app\build\outputs\apk\debug\app-debug.apk
```

**What does each part mean?**

| Part | Meaning |
|------|---------|
| `.\gradlew.bat` | Run the Gradle wrapper (Windows). On Mac/Linux: `./gradlew` |
| `assembleDebug` | Build the debug variant of the app |
| `--no-daemon` | Don't keep Gradle running in background after build (saves memory) |

### How to Build (Android Studio)

1. Open the project in Android Studio
2. Click **Build** menu → **Build Bundle(s) / APK(s)** → **Build APK(s)**
3. Wait for the build to complete
4. Click the "locate" link in the notification to find the APK

### How to Build a Release APK

A release APK requires a **signing key** (a cryptographic certificate that proves you're the author):

1. In Android Studio: **Build** → **Generate Signed Bundle / APK**
2. Choose **APK**
3. Create a new keystore or use an existing one:
   - **Key store path:** Where to save the keystore file
   - **Password:** Remember this! You need it for every future update
   - **Key alias:** A name for your key (e.g., "screenlock")
   - **Validity:** 25+ years is recommended
4. Select **release** build type
5. Click **Create**

> ⚠️ **NEVER lose your keystore file or password!** You need the exact same key to publish updates to the Play Store. If you lose it, you must publish as a completely new app.

### What Happens During a Build?

```
Source Code (.kt files)
        ↓
    Kotlin Compiler
        ↓
    Java Bytecode (.class files)
        ↓
    D8/R8 Compiler
        ↓
    Dalvik Bytecode (.dex files)    ← Android's own bytecode format
        ↓
    + Resources (icons, strings, XML)
    + AndroidManifest.xml
    + Signing certificate
        ↓
    ═══════════════════
    ║   APK file  ║
    ═══════════════════
```

---

## 13. Installing the APK on Your Phone

### Method 1: ADB (Android Debug Bridge) — Via USB

```bash
# Make sure your phone is connected and USB debugging is enabled
adb install app-debug.apk
```

If the app is already installed and you want to update:
```bash
adb install -r app-debug.apk    # -r = replace existing
```

### Method 2: Direct Transfer

1. Copy the APK file to your phone (USB, email, Google Drive, WhatsApp, etc.)
2. Open the file on your phone using a file manager
3. Android will ask: "Do you want to install this app?"
4. You may need to enable **"Install from unknown sources"**:
   - Android 8+: Settings → Apps → Special Access → Install Unknown Apps → [Your file manager] → Allow
   - Older Android: Settings → Security → Unknown Sources → Enable
5. Tap **Install**

### Method 3: Run Directly from Android Studio

1. Connect your phone via USB
2. Your phone appears in the device dropdown (top toolbar)
3. Click the green **Run ▶** button
4. Android Studio builds the APK and installs it automatically

---

## 14. ADB (Android Debug Bridge) — All Commands Explained

**ADB** is a command-line tool that lets you communicate with your Android device from your computer.

### Essential ADB Commands

```bash
# Check if your device is connected
adb devices
# Output: List of devices attached
#         4L8DJREMPVMZTKSC    device     ← "device" means connected & authorized

# Install an APK
adb install path/to/app.apk

# Install an APK (replace existing)
adb install -r path/to/app.apk

# Uninstall an app (by package name)
adb uninstall com.screen.lock

# Restart the ADB server (fixes connection issues)
adb kill-server
adb start-server

# Open a shell on the device
adb shell

# Take a screenshot
adb shell screencap -p /sdcard/screenshot.png
adb pull /sdcard/screenshot.png

# View real-time app logs
adb logcat

# View logs for a specific app
adb logcat --pid=$(adb shell pidof com.screen.lock)
```

### Device Authorization

When you connect a phone for the first time, ADB shows "unauthorized":
```
4L8DJREMPVMZTKSC    unauthorized
```

**Fix:** Look at your phone screen — there's a popup asking "Allow USB debugging?" Check "Always allow from this computer" and tap **Allow**.

If the popup doesn't appear:
```bash
adb kill-server      # Stop ADB
adb devices          # Restart ADB — popup should appear on phone
```

---

## 15. Git & GitHub — Version Control Explained

### What Is Git?

**Git** is a version control system. It tracks changes to your files over time. Think of it as:
- An **undo history** for your entire project
- A way to **collaborate** with others without overwriting each other's work
- A **backup system** that stores every version of your code

### What Is GitHub?

**GitHub** is a website that hosts Git repositories online. It's like Google Drive but specifically designed for code.

### Git Global Configuration

This is set once and applies to all your projects:

```bash
# Set your name (shown in commit history)
git config --global user.name "maripally-gautam"

# Set your email (must match your GitHub email)
git config --global user.email "maripallygautam@gmail.com"

# Verify your settings
git config --global --list
```

This is stored in the file `C:\Users\marip\.gitconfig`.

### Git Commands Used in This Project

```bash
# 1. Initialize a new Git repository
git init
# Creates a hidden .git/ folder that stores all version history

# 2. Stage all files for commit
git add .
# The "." means "all files". This tells Git which files to include in the next commit.

# 3. Check what's staged
git status
# Shows which files are staged (green), modified (red), or untracked

# 4. Commit (save a snapshot)
git commit -m "Your commit message here"
# Creates a permanent snapshot of all staged files with a description

# 5. Connect to a remote repository (GitHub)
git remote add origin https://github.com/maripally-gautam/Screen-Lock.git
# "origin" is a nickname for the GitHub URL
# You only need to do this once per project

# 6. Push your code to GitHub
git push -u origin master
# Uploads your commits to GitHub
# -u = set this as the default (next time you can just type "git push")
# origin = the remote (GitHub)
# master = the branch name
```

### What Is `.gitignore`?

The `.gitignore` file tells Git which files/folders to **ignore** (not track). In our project:

```gitignore
# Built APK files — these are generated, not source code
*.apk
*.aar

# Gradle cache — downloaded libraries and build cache
.gradle/
build/

# Local configuration — contains YOUR computer's SDK path
local.properties

# Android Studio settings — personal IDE preferences
*.iml
.idea/

# Signing keys — NEVER upload these to GitHub!
*.jks
*.keystore

# OS-generated files — useless system files
.DS_Store        # Mac
Thumbs.db        # Windows
```

**Why ignore these files?**
- **Build outputs** (`.apk`, `build/`) — Can be regenerated from source code
- **IDE settings** (`.idea/`) — Different for every developer
- **Local config** (`local.properties`) — Contains your computer-specific SDK path
- **Signing keys** (`.jks`) — These are **secret!** Uploading them would let anyone impersonate you
- **Caches** (`.gradle/`) — Downloaded dependencies (huge, re-downloadable)

---

## 16. Troubleshooting — Common Problems & Fixes

### Problem: "Locked by Device Admin" (can't use fingerprint)

**Cause:** You're using the Device Admin method (`lockNow()`) which triggers an administrative lock.

**Fix:** Use the updated version with Accessibility Service. Uninstall the old app and install the new version.

### Problem: ADB says "device unauthorized"

**Fix:**
1. Check your phone for the "Allow USB debugging?" popup
2. If no popup appears:
   ```bash
   adb kill-server
   adb devices
   ```
3. Check your phone again for the popup

### Problem: Can't uninstall the app

**Cause:** Device Admin apps can't be uninstalled directly.

**Fix:**
1. Go to **Settings → Security → Device Admin Apps**
2. Find **Screen Lock** → tap it → **Deactivate**
3. Now you can uninstall normally

### Problem: Gradle build fails

**Common fixes:**
```bash
# Clean the build cache
.\gradlew.bat clean

# Rebuild
.\gradlew.bat assembleDebug --no-daemon

# If Gradle itself is corrupted, delete its cache
# (on Windows)
Remove-Item -Recurse -Force "$env:USERPROFILE\.gradle\caches"
```

### Problem: Accessibility Service keeps getting disabled

Some phone manufacturers (Xiaomi, Huawei, Samsung) aggressively kill background services. Fix:
1. **Settings → Battery → Screen Lock → Don't optimize** (varies by manufacturer)
2. **Settings → Apps → Screen Lock → Auto-start → Enable**
3. Lock the app in Recent Apps (swipe down on the app card, or press the lock icon)

---

## 17. How to Modify This App

### Change the App Name

Edit `app/src/main/res/values/strings.xml`:
```xml
<string name="app_name">My Lock App</string>
```

### Change the Package Name

1. Edit `applicationId` in `app/build.gradle`:
   ```groovy
   applicationId "com.your.newname"
   ```
2. Update `namespace` in `app/build.gradle`:
   ```groovy
   namespace 'com.your.newname'
   ```
3. Rename the folder path: `app/src/main/java/com/your/newname/`
4. Update `package` declaration in all `.kt` files:
   ```kotlin
   package com.your.newname
   ```

### Change the App Icon

1. Create a new icon design in SVG or PNG format
2. In Android Studio: Right-click `res` → **New → Image Asset**
3. Choose **Launcher Icons (Adaptive and Legacy)**
4. Select your image → Adjust → **Next → Finish**

### Add a Vibration on Lock

Add to `AndroidManifest.xml`:
```xml
<uses-permission android:name="android.permission.VIBRATE" />
```

Add to `MainActivity.kt` before `lockScreen()`:
```kotlin
val vibrator = getSystemService(Context.VIBRATOR_SERVICE) as Vibrator
vibrator.vibrate(50)  // Vibrate for 50 milliseconds
```

---

## 18. Publishing to Google Play Store

If you want to publish this app on the Play Store:

1. **Create a Google Play Console account** ($25 one-time fee) at [play.google.com/console](https://play.google.com/console)
2. **Generate a signed release APK** (see Section 12)
3. **Create a new app** in Play Console
4. **Fill in the app details:**
   - App name, description, screenshots
   - Privacy policy (required, even for simple apps)
   - Content rating questionnaire
   - Target audience
5. **Upload the APK** (or Android App Bundle `.aab`)
6. **Submit for review** — Google reviews the app (usually 1-7 days)

### Privacy Policy Requirement

Since the app uses Accessibility Service, Google requires a detailed privacy policy explaining:
- What data the service can access (none, in our case)
- How data is used (not applicable)
- That the app doesn't collect or transmit any data

---

## 19. Uninstalling the App

### If Using Accessibility Service (Android 9+)

1. **Settings → Accessibility → Screen Lock → Turn OFF**
2. **Settings → Apps → Screen Lock → Uninstall**

Or via ADB:
```bash
adb uninstall com.screen.lock
```

### If Using Device Admin (Android 8 and below)

You **must** deactivate Device Admin first:

1. **Settings → Security → Device Admin Apps → Screen Lock → Deactivate**
2. **Settings → Apps → Screen Lock → Uninstall**

Or via ADB (force uninstall):
```bash
adb shell dpm remove-active-admin com.screen.lock/.MyDeviceAdminReceiver
adb uninstall com.screen.lock
```

---

## 20. Glossary — Key Terms Explained

| Term | Definition |
|------|-----------|
| **Activity** | A single screen in an Android app. Our app has one invisible activity. |
| **ADB** | Android Debug Bridge — a command-line tool for communicating with Android devices via USB. |
| **APK** | Android Package Kit — the file format for installing apps on Android. |
| **API Level** | A number representing an Android version (e.g., API 28 = Android 9 Pie). |
| **Adaptive Icon** | Two-layer icon (foreground + background) that Android shapes based on the device. |
| **Build.gradle** | Configuration files that tell Gradle how to build your app. |
| **Bundle** | Android App Bundle (.aab) — a newer, more efficient format than APK for Play Store. |
| **Bytecode** | Intermediate code produced by the compiler, executed by the runtime. |
| **Companion Object** | Kotlin's equivalent of static members — shared across all instances of a class. |
| **compileSdk** | The Android API level used for compilation (doesn't limit which devices can run the app). |
| **D8/R8** | Google's compiler that converts Java bytecode to Dalvik bytecode (.dex files). |
| **Dalvik** | Android's original runtime engine (replaced by ART but the bytecode format remains). |
| **DEX** | Dalvik Executable — the bytecode format that runs on Android devices. |
| **Device Admin** | An Android feature that gives apps limited administrative control over the device. |
| **Finish()** | Destroys the current activity and removes it from memory. |
| **Git** | A distributed version control system for tracking changes in code. |
| **GitHub** | A web platform for hosting Git repositories and collaborating on code. |
| **Gradle** | The build automation tool used by Android to compile code and create APKs. |
| **Gradle Wrapper** | A script (`gradlew`) that downloads and uses the correct Gradle version automatically. |
| **Intent** | A messaging object used to request an action from another app component. |
| **Intent Filter** | Declares what types of intents a component can respond to. |
| **JDK** | Java Development Kit — provides the compiler and tools needed to build Java/Kotlin code. |
| **Keystore** | A file containing cryptographic keys used to digitally sign your app. |
| **Kotlin** | A modern programming language for Android, developed by JetBrains, recommended by Google. |
| **Manifest** | `AndroidManifest.xml` — the file that declares all app components, permissions, and metadata. |
| **minSdk** | The minimum Android version required to install the app. |
| **Mipmap** | Resource folder for launcher icons at different density levels. |
| **Namespace** | The unique package identifier used for code generation and resource referencing. |
| **ProGuard/R8** | A tool that shrinks, optimizes, and obfuscates compiled code. |
| **Repository** | An online source where Gradle downloads libraries (e.g., Google's Maven, Maven Central). |
| **Resource** | Non-code files (images, strings, colors) stored in the `res/` folder. |
| **SDK** | Software Development Kit — a collection of tools and libraries for building software. |
| **Service** | An Android component that runs in the background without a user interface. |
| **targetSdk** | The Android version the app is designed and tested for. |
| **Theme** | A collection of visual styles applied to the app (colors, fonts, etc.). |
| **Theme.NoDisplay** | A special theme that makes an activity completely invisible. |
| **Toast** | A brief popup message shown at the bottom of the screen. |
| **USB Debugging** | A developer mode feature that allows ADB communication over USB. |
| **Vector Drawable** | An XML-based image format that scales to any size without losing quality. |
| **Version Code** | An integer that increases with each app update (used by Play Store). |
| **Version Name** | A human-readable version string (e.g., "1.0", "2.3.1"). |
| **XML** | eXtensible Markup Language — used for layouts, configurations, and resources in Android. |

---

## 🎯 Quick Reference Card

```
╔══════════════════════════════════════════════════════════════╗
║                    SCREEN LOCK - QUICK REF                   ║
╠══════════════════════════════════════════════════════════════╣
║                                                              ║
║  Build APK:     .\gradlew.bat assembleDebug --no-daemon      ║
║  APK Location:  app\build\outputs\apk\debug\app-debug.apk   ║
║  Install (ADB): adb install app-debug.apk                   ║
║  Uninstall:     adb uninstall com.screen.lock                ║
║  Push to Git:   git add . && git commit -m "msg" && git push ║
║                                                              ║
║  Package:       com.screen.lock                              ║
║  Min Android:   5.0 (API 21)                                 ║
║  Target:        Android 14 (API 34)                          ║
║  Language:      Kotlin                                       ║
║  Size:          ~3 MB                                        ║
║                                                              ║
║  GitHub: github.com/maripally-gautam/Screen-Lock             ║
╚══════════════════════════════════════════════════════════════╝
```

---

*This documentation was written as part of the Screen Lock Android app project. For questions or issues, visit the [GitHub repository](https://github.com/maripally-gautam/Screen-Lock).*
