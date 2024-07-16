# Bug Tracking

This Bug Tracking page documents minor issues that were not significant enough to create a dedicated issue on GitHub but still caused speed bumps during development. It includes a description of each problem and how it was resolved, helping to maintain a record of challenges faced and solutions implemented.

## Known Issues and Resolutions

### Issue 1: Unresolved reference: R

**Date**: 2024-07-16

**Description**:
- Error: `Unresolved reference: R` on line `painter = painterResource(R.drawable.campus_map),`.

**Cause**:
- The resource identifier `R` was not being generated correctly, possibly due to syntax errors in XML files or incorrect resource file naming.

**Solution**:
- Clean and rebuild the project using `Build > Clean Project` and `Build > Rebuild Project`.
- Ensure all resource files follow proper naming conventions (lowercase, underscores).
- Ensure there are no syntax errors in any XML files.

---

### Issue 2: Unable to find Gradle tasks to build

**Date**: 2024-07-16

**Description**:
- Error message: `Unable to find Gradle tasks to build`.

**Cause**:
- Possible misconfiguration in the project’s Gradle files or incorrect project structure.

**Solution**:
- Ensure the project structure follows standard conventions.
- Update `settings.gradle.kts` to correctly include the app module and repositories.
- Sync project with Gradle files using `File > Sync Project with Gradle Files`.
- Clean and rebuild the project.

---

### Issue 3: Version mismatch warning for Android Gradle Plugin

**Date**: 2024-07-16

**Description**:
- Warning: `Project was built with Android Gradle Plugin (AGP) 8.0.2 but it is synced with 8.5.1`.

**Cause**:
- Mismatch between the AGP version specified in `libs.versions.toml` and the version used in the project.

**Solution**:
- Update `libs.versions.toml` to use the same AGP version throughout the project.
- Ensure consistency by syncing project files and rebuilding the project.

---

### Issue 4: Dependency resolution errors for Jetpack Compose

**Date**: 2024-07-16

**Description**:
- Errors indicating failed resolution of various Jetpack Compose dependencies, e.g., `Failed to resolve: androidx.compose.ui:ui-tooling:2023.05.01`.

**Cause**:
- Incorrect or non-existent versions specified for Jetpack Compose dependencies.

**Solution**:
- Updated `libs.versions.toml` to use valid and stable versions for Jetpack Compose BOM and related dependencies.
- Synced project with Gradle files and rebuilt the project to resolve dependencies.

---

### Future Issues

- Any new issues encountered will be documented here along with their resolutions.

---
