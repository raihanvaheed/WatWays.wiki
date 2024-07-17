# Production Journal

Welcome to the Production Journal for WatWays. This page logs significant commits and updates made to the project. Each entry includes a detailed description of the changes, the rationale behind them, and any challenges faced during the implementation.

## Entries

### Branch: master

#### Major Merge: Initial Setup and Project Initialization

**Date**: 2024-07-16

**Description**:
- Initialized the Android project using Android Studio.
- Set up the project structure and added necessary dependencies.
- Implemented the initial version of the campus map feature.
- Added the project to a GitHub repository.
- Initialized Git in Android Studio and committed initial changes.
- Updated various dependencies to their latest stable versions.
- Fixed configuration issues related to the Android Gradle Plugin.

**Details**:
- Created the base project using Android Studio.
- Configured the project to use Kotlin and Jetpack Compose.
- Added necessary dependencies for AndroidX libraries and Jetpack Compose.
- Added a placeholder for the campus map.
- Created a new repository on GitHub named `WatWays`.
- Initialized Git in Android Studio and linked it to the GitHub repository.
- Committed the initial project setup and pushed it to GitHub.
- Updated `libs.versions.toml` to use the latest stable versions for dependencies.
- Resolved issues related to mismatched AGP versions.
- Synced project with Gradle files and rebuilt the project.

**Challenges**:
- Setting up Jetpack Compose with the correct dependencies.
- Ensuring the campus map was displayed correctly on different screen sizes.
- Ensuring proper Git setup in Android Studio.
- Resolving dependency resolution issues and ensuring compatibility.

**Solutions**:
- Followed the official Jetpack Compose documentation to resolve dependency issues.
- Used ConstraintLayout to ensure proper scaling of the campus map.
- Followed GitHub's documentation for integrating Git with Android Studio.
- Checked official documentation and release notes for the latest stable versions.
- Synchronized Gradle files and rebuilt the project to ensure all dependencies were correctly resolved.

---

### Future Updates

- New major and minor merges will be documented here as the project progresses.

---

### Project Structure

```
WatWays/
├── app/
│   ├── build.gradle.kts
│   ├── src/
│   │   ├── main/
│   │   │   ├── AndroidManifest.xml
│   │   │   ├── java/com/example/watways/
│   │   │   │   └── MainActivity.kt
│   │   │   ├── res/
│   │   │   │   ├── drawable/
│   │   │   │   │   └── campus_map.png
│   │   │   │   ├── layout/
│   │   │   │   └── values/
│   │   │   └── ui/theme/
│   │   │       ├── Theme.kt
│   │   │       └── Color.kt
│   │   │       └── Typography.kt
│   │   └── test/
│   │       └── java/
│   └── build/
│       └── outputs/
├── build.gradle.kts
├── settings.gradle.kts
└── gradle/
    └── wrapper/
        ├── gradle-wrapper.jar
        └── gradle-wrapper.properties
```

