The Fact Cat App is designed with a modular architecture to ensure scalability, maintainability, and ease of testing. The architecture leverages several modern Android development best practices.

## Overview

The application is divided into multiple modules, each responsible for a specific feature or layer of the app. The key modules are:

- `app`: The main application module, which serves as the entry point of the application.
- `core`: Contains shared resources and utilities used across the app.
- `feature-home`: Responsible for the home screen functionality.
- `feature-history`: Manages the fact history screen.
- `feature-search`: Handles the search functionality.
- `feature-quiz`: Manages the quiz feature.

## Layers

The architecture follows a clean architecture approach, separating the code into different layers:

### Presentation Layer

- **UI Components**: Jetpack Compose is used for building the user interface. Each feature module contains its own set of composables for rendering UI.
- **ViewModels**: Each screen has its own ViewModel, which handles the business logic and state management for the UI. The ViewModels use `StateFlow` for managing UI state.

### Domain Layer

- **Use Cases**: Business logic is encapsulated in use case classes, which are called by the ViewModels. This layer contains all the application's business rules.

### Data Layer

- **Repositories**: Repositories provide a clean API for data access to the rest of the app. They handle data operations and abstract the underlying data sources.
- **Data Sources**: This includes local data sources (e.g., Room database) and remote data sources (e.g., Retrofit for network calls).

## Dependency Injection

The project uses Dagger Hilt for dependency injection, which simplifies the process of providing dependencies across different parts of the app.

## Navigation

Jetpack Navigation Component is used for handling navigation within the app. The navigation graph is modularized, with each feature module having its own navigation setup.

## Testing

The project includes unit tests and UI tests to ensure the correctness of the application. Key testing libraries used are JUnit, MockK, and Espresso.

### Example

An example flow in the application:

1. **User Interaction**: User interacts with the UI (e.g., clicks a button).
2. **ViewModel**: The ViewModel processes the interaction and calls the appropriate use case.
3. **Use Case**: The use case performs the business logic and interacts with the repository to get or update data.
4. **Repository**: The repository fetches data from the data source (network or database).
5. **Data Source**: The data source returns the data to the repository, which then passes it to the use case, and subsequently to the ViewModel.
6. **UI Update**: The ViewModel updates the UI state, and the UI components render the updated state.

## Diagram

```
+---------------+        +---------------+        +---------------+        +---------------+
|   User        |        |   ViewModel   |        |   Use Case    |        |   Repository  |
|   Interaction |  --->  |   (StateFlow) |  --->  |               |  --->  |               |
+---------------+        +---------------+        +---------------+        +---------------+
                                                                                ^
                                                                                |
                                                                                v
                                                                          +---------------+
                                                                          | Data Sources  |
                                                                          | (Network/DB)  |
                                                                          +---------------+
```

For more details on each module and layer, refer to the specific sections in this Wiki.
```