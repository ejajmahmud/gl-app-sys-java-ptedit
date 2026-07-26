# PTEdit

PTEdit is a lightweight WYSIWYG plain text editor written in Java and Swing. It is inspired by the classic Common Desktop Environment (CDE) and Motif user interface found on traditional UNIX workstations.

The goal of PTEdit is to provide a simple text editing experience with a nostalgic desktop appearance while remaining portable across modern Java-supported platforms.

## Features

- Plain text editing
- Classic Motif/CDE-inspired interface
- Cross-platform Java application
- Font selection support
- Lightweight and easy to build

## Requirements

- Java Development Kit (JDK) 17 or newer
- Apache Maven 3.8 or newer

Verify your installation:

```bash
java -version
mvn -version
```

## Building

Clone the repository:

```bash
git clone https://gitlab.com/vinarisoftware/PTEdit.git
cd PTEdit
```

Compile and package the application:

```bash
mvn clean package
```

This command creates an executable JAR containing all required dependencies.

## Running

After building, run:

```bash
java -jar target/PTEdit-jar-with-dependencies.jar
```

You can also run directly from Maven:

```bash
mvn exec:java
```

## Project Structure

```text
src/
├── main/
│   ├── java/org/vinarisoftware/ptedit
│   └── resources/
pom.xml
```

## Dependencies

PTEdit uses the following external library:

- fontchooser 3.1.0

All required dependencies are bundled into the generated JAR.

## License

- BSD 3-Clause License

## Author

Vinari Software
