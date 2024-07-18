The Fact Cat App leverages several third-party libraries to enhance development efficiency, maintainability, and overall app performance. Below is a list of key libraries used in the project, along with their purposes.

## Core Libraries

### 1. **Kotlin**
- **Version**: 1.9.24
- **Description**: Kotlin is the primary language used for development in this project. It offers modern language features and improved syntax over Java.

### 2. **Jetpack Compose**
- **Version**: 1.6.8
- **Description**: A modern toolkit for building native Android UI. Compose simplifies and accelerates UI development on Android with less code, powerful tools, and intuitive Kotlin APIs.
- **Modules**:
  - `androidx.compose.ui:ui`
  - `androidx.compose.ui:ui-tooling-preview`
  - `androidx.compose.material3:material3`

### 3. **Jetpack Navigation**
- **Version**: 2.7.7
- **Description**: Used for implementing navigation within the app. It simplifies navigation and provides a consistent user experience.
- **Module**: `androidx.navigation:navigation-compose`

### 4. **Dagger Hilt**
- **Version**: 2.51.1
- **Description**: A dependency injection library for Android that reduces the boilerplate of doing manual dependency injection in your project.
- **Modules**:
  - `com.google.dagger:hilt-android`
  - `com.google.dagger:hilt-android-compiler`

### 5. **OkHttp**
- **Version**: 4.12.0
- **Description**: An efficient HTTP & HTTP/2 client for Android and Java applications.
- **Module**: `com.squareup.okhttp3:okhttp`

### 6. **Retrofit**
- **Version**: 2.11.0
- **Description**: A type-safe HTTP client for Android and Java, used for network calls.
- **Module**: `com.squareup.retrofit2:retrofit`

### 7. **Kotlin Serialization**
- **Version**: 1.5.1
- **Description**: A Kotlin multiplatform library that offers support for JSON serialization and deserialization.
- **Module**: `org.jetbrains.kotlinx:kotlinx-serialization-json`

### 8. **DataStore**
- **Version**: 1.1.1
- **Description**: A Jetpack library for data storage that offers an easy way to store key-value pairs and typed objects.
- **Modules**:
  - `androidx.datastore:datastore-preferences`
  - `androidx.datastore:datastore`

## UI & Animation Libraries

### 9. **Lottie**
- **Version**: 6.4.1
- **Description**: A library for parsing Adobe After Effects animations exported as JSON with Bodymovin and rendering them natively on mobile.
- **Module**: `com.airbnb.android:lottie-compose`

## Testing Libraries

### 10. **JUnit**
- **Version**: 4.13.2
- **Description**: A popular unit testing framework for Java and Kotlin.
- **Modules**:
  - `junit:junit`
  - `org.junit.jupiter:junit-jupiter-api`
  - `org.junit.jupiter:junit-jupiter-engine`

### 11. **MockK**
- **Version**: 1.13.11
- **Description**: A modern mocking library for Kotlin.
- **Modules**:
  - `io.mockk:mockk`
  - `io.mockk:mockk-android`

## Utility Libraries

### 12. **Chucker**
- **Version**: 4.0.0
- **Description**: An HTTP inspector for Android, useful for debugging network requests.
- **Modules**:
  - `com.github.chuckerteam.chucker:library`
  - `com.github.chuckerteam.chucker:library-no-op`

### 13. **Firebase**
- **Version**: 33.1.2 (BOM)
- **Description**: Various Firebase services integrated using the Firebase BOM.
- **Modules**:
  - `com.google.firebase:firebase-bom`
  - `com.google.firebase:firebase-crashlytics`

## Build & Configuration

### 14. **Android Gradle Plugin (AGP)**
- **Version**: 8.5.1
- **Description**: The official Android build tool.

### 15. **Google Services Plugin**
- **Version**: 4.4.2
- **Description**: Plugin for managing Firebase and Google services configuration.
- **Module**: `com.google.gms:google-services`

### 16. **Protobuf**
- **Version**: 4.27.2
- **Description**: Protocol buffers for data serialization.
- **Module**: `com.google.protobuf:protobuf-kotlin-lite`

For more details on how these libraries are used and configured, refer to the specific sections in the project's documentation.
