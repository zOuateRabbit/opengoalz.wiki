# Contributing Guidelines

We welcome contributions to OpenGoalz! Follow these guidelines to get started.

## How to Contribute

1. **Fork the Repository**:
   - Click the "Fork" button on the GitHub repository page.

2. **Create a Feature Branch**:

   ```bash
   git checkout -b feature/your-feature-name
   ```

3. **Make Changes**:
   - Write clean, well-documented code.
   - Follow the project's coding standards.

4. **Run Tests**:
   - Ensure all tests pass before submitting your changes.

5. **Submit a Pull Request**:
   - Push your changes to your forked repository.
   - Open a pull request to the `main` branch of the original repository.

## Development Environment

### Prerequisites

Before contributing, ensure you have the following installed:

- [Flutter](https://flutter.dev/docs/get-started/install) (latest stable version)
- [Dart](https://dart.dev/get-dart) (comes with Flutter)
- [PostgreSQL](https://www.postgresql.org/download/) (version 12 or higher)
- [Git](https://git-scm.com/)
- A code editor, such as [Visual Studio Code](https://code.visualstudio.com/) or [Android Studio](https://developer.android.com/studio)

### Setting Up the Project

1. **Clone the Repository**:

   ```bash
   git clone https://github.com/Pierre160493/opengoalz.git
   cd opengoalz
   ```

2. **Install Flutter Dependencies**:

   ```bash
   flutter pub get
   ```

3. **Set Up PostgreSQL**:
   - Create a PostgreSQL database.
   - Apply the database schema (if provided in the repository).
   - Update the database connection settings in the project (e.g., `lib/config/database_config.dart`).

4. **Run the Application**:

   ```bash
   flutter run
   ```

5. **Run Tests**:

   ```bash
   flutter test
   ```

## Coding Standards

- Use meaningful commit messages.
- Follow the [Effective Dart](https://dart.dev/guides/language/effective-dart) guidelines.
- Write unit tests for new features.
- Ensure database queries are optimized and secure (e.g., use parameterized queries to prevent SQL injection).

## Communication

- Use GitHub Issues to report bugs or suggest features.
- Join our community discussions on [GitHub Discussions](https://github.com/Pierre160493/opengoalz/discussions).

## Additional Notes

- Ensure your code is formatted using `flutter format` before submitting a pull request.
- If you add new dependencies, update the `pubspec.yaml` file and run `flutter pub get`.
- For database migrations, include migration scripts and update the documentation if necessary.
