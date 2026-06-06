# 🛡️ Secure Notes Manager - Java File I/O Project

A lightweight command-line Notes Management System developed in Java that demonstrates secure file handling, persistent data storage, and exception management principles commonly used in software development and cybersecurity environments.

---

## 📌 Project Overview

This application allows users to create and manage notes through a simple command-line interface. Notes are stored locally using Java File I/O operations, enabling persistent storage across program executions.

The project was developed as part of a Java Developer Internship task to demonstrate practical understanding of:

* File Handling
* Exception Handling
* Data Persistence
* Java Collections & I/O Streams
* Secure Coding Practices

---

## 🚀 Features

### 📝 Note Creation

* Create and save notes instantly.
* Supports multiple entries.

### 📂 Persistent Storage

* Notes are stored in a local text file.
* Data remains available after program termination.

### 📖 Note Retrieval

* Read all previously stored notes.
* Efficient file reading using BufferedReader.

### ⚠️ Error Handling

* Handles file-related exceptions gracefully.
* Prevents application crashes due to I/O errors.

---

## 🔒 Security Considerations

This project follows basic secure coding practices:

* Uses exception handling to prevent unexpected failures.
* Implements controlled file access.
* Utilizes Java's try-with-resources mechanism to avoid resource leaks.
* Prevents improper file closure issues.

---

## 🛠️ Technologies Used

| Technology              | Purpose                 |
| ----------------------- | ----------------------- |
| Java                    | Core Development        |
| FileWriter              | Writing Notes           |
| FileReader              | Reading Files           |
| BufferedReader          | Efficient File Reading  |
| Exception Handling      | Error Management        |
| VS Code / IntelliJ IDEA | Development Environment |

---

## 📁 Project Structure

Java-Notes-App/

├── NotesApp.java

├── notes.txt

└── README.md

---

## ▶️ Execution Steps

### Compile

```bash
javac NotesApp.java
```

### Run

```bash
java NotesApp
```

---

## 🎯 Learning Outcomes

Through this project, I gained hands-on experience with:

* Java File I/O Operations
* Persistent Data Storage
* Resource Management
* Exception Handling
* Secure Programming Fundamentals

---

## 👨‍💻 Author

**Santhosh Reddy**

Cybersecurity Enthusiast | Bug Bounty Hunter | Java Developer

Focused on Secure Software Development, Web Security, Ethical Hacking, and Vulnerability Assessment.

---

## ⭐ Future Enhancements

* Password Protected Notes
* Note Encryption (AES)
* Search Functionality
* Edit/Delete Notes
* Export Notes Feature
* GUI Version using Java Swing

---

### "Security is not a product, but a process." — Bruce Schneier
