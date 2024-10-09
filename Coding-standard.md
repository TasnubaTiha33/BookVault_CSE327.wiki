# General Principles

- **Consistency**: Follow the same conventions throughout the codebase.
- **Readability**: Write code that is easy to understand. Use descriptive names and avoid abbreviations.
- **Modularity**: Break code into smaller, reusable components or functions.
- **Documentation**: Comment code and provide documentation where necessary.
- **Error Handling**: Ensure all errors are handled gracefully and informative messages are provided.

# File Organization

- Organize code into modules/packages based on functionality (e.g., models, controllers, services, etc.).
- Separate configuration files (e.g., config, constants) from application logic.

# Naming Conventions

- **Files and Directories**: Use snake_case for files and directories (e.g., `book_vault.js`).
- **Classes**: Use PascalCase (e.g., `Book`, `UserAccount`).
- **Variables**: Use camelCase (e.g., `bookTitle`, `authorName`).
- **Constants**: Use UPPER_SNAKE_CASE (e.g., `MAX_BOOK_LIMIT`).
- **Functions**: Use camelCase (e.g., `getBookDetails`, `fetchAuthor`).

# Formatting and Style

- **Indentation**: Use 4 spaces per indentation level. Do not use tabs.
- **Line Length**: Limit lines to 80-100 characters and break longer lines for readability.
- **Braces**: Place opening braces on the same line (e.g., `if (condition) {`).
- **Spaces**: Use spaces around operators (e.g., `a + b`), after commas, and before/after curly braces in object literals (e.g., `{ key: value }`).

# Comments and Documentation

- Write descriptive comments for complex or non-obvious code sections.

# Functions and Methods

- Keep functions small and focused; they should do one thing.
- Limit function arguments to 3 or fewer. If more arguments are needed, use an object parameter.

# Variables

- Declare variables with `const` when possible. Use `let` if reassignment is needed.
- Avoid using global variables unless absolutely necessary.
- Use descriptive and meaningful names for variables.

# Classes and Objects

- Each class should be in its own file.
- Follow the **Single Responsibility Principle**: A class should only have one responsibility.
- Initialize objects using constructor parameters or methods rather than directly setting properties from outside the class.

# Error Handling

- Use `try-catch` blocks for handling errors.
- Log meaningful error messages that provide enough context.

# Testing

- Follow **Test-Driven Development** where possible.
- Write unit tests for individual functions and components.

# Security Considerations

- Store sensitive data securely and avoid hardcoding secrets in code.
- Use environment variables for configuration values like database credentials.
- Implement authentication and authorization checks for all protected routes or actions.

# Coding Language/Framework Standards

- Follow best practices and guidelines for the **Flask** framework.
