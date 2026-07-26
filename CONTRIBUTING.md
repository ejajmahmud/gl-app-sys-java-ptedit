# Contributing to PTEdit

Thank you for your interest in contributing to PTEdit! This project is a lightweight Java Swing text editor inspired by the classic CDE/Motif desktop environment.

We welcome improvements, bug fixes, and ideas that help keep the project stable, clean, and easy to use.

---

## Getting Started

### 1. Fork the repository

Click the **Fork** button on GitHub and clone your fork locally:

```bash
git clone https://github.com/your-username/PTEdit.git
cd PTEdit
```

### 2. Set up the project

Make sure you have:

- JDK 17+
- Maven 3.8+

Verify:

```bash
java -version
mvn -version
```

Build the project:

```bash
mvn clean package
```

Run it:

```bash
java -jar target/PTEdit-jar-with-dependencies.jar
```

---

## Development Guidelines

### Code Style

- Use clear and consistent naming conventions
- Keep methods small and focused
- Prefer readability over cleverness
- Follow standard Java conventions

### UI (Swing) Guidelines

Since PTEdit mimics the Motif/CDE style:

- Keep UI elements consistent with the retro theme
- Avoid modern-looking components that break the aesthetic
- Test layout changes across different screen sizes

### Commit Messages

Use clear and descriptive commit messages:

Good:
```
Fix crash when opening empty file
Add font size selector to toolbar
Improve scrollbar behavior in editor
```

Bad:
```
fix stuff
update
misc changes
```

---

## Reporting Issues

If you find a bug, please open an issue and include:

- Steps to reproduce
- Expected behavior
- Actual behavior
- Java version
- Screenshots if applicable

---

## Pull Request Process

1. Create a feature branch:

```bash
git checkout -b feature/my-feature
```

2. Make your changes
3. Test your changes thoroughly
4. Commit with clear messages
5. Push and open a Pull Request

Make sure your PR:

- Builds successfully with Maven
- Does not break existing functionality
- Matches the project’s UI style

---

## Code of Conduct

Be respectful and constructive. This is a small project focused on simplicity and learning.

---

## Ideas for Contributions

If you're looking for ideas:

- Improve Motif/CDE UI accuracy
- Add keyboard shortcuts
- Improve font handling
- Add file open/save enhancements
- Fix UI layout inconsistencies