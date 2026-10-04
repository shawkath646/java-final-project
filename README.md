<!-- HEADER SECTION -->
<div align="center">

# Library Management System

**An enterprise desktop library management platform built with Java 25, JavaFX, and MySQL.**

<!-- BADGES -->
[![Platform](https://img.shields.io/badge/Platform-Desktop%20%7C%20JavaFX-0A66C2?style=flat-square)](#)
[![Author](https://img.shields.io/badge/Author-Shawkat%20Hossain%20Maruf-black?style=flat-square)](https://shawkath646.dev)
[![Ecosystem](https://img.shields.io/badge/Ecosystem-clouburstlab-2563EB?style=flat-square)](https://clouburstlab.com)
[![Course](https://img.shields.io/badge/Course-Java%20and%20Lab-orange?style=flat-square)](#)
[![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)](#-license)
[![Java](https://img.shields.io/badge/Java-25-007396?style=flat-square&logo=openjdk&logoColor=white)](#)

</div>

---

### 📋 Project Overview

| Property | Details |
| :--- | :--- |
| **Author** | [Shawkat Hossain Maruf](https://shawkath646.dev) |
| **Course** | Java and Lab |
| **Platform** | Desktop Application (JavaFX 25 / Cross-Platform) |
| **Period / Timeline** | Fall 2025 (Nov 2025) |
| **Status** | Completed / Academic Project |
| **Primary Stack** | Java 25, JavaFX 25, MySQL 8.0, iText PDF, Gson, Maven |

---

> [!IMPORTANT]
> **Academic Coursework Notice**  
> This project was developed as a comprehensive semester project for the **Java and Lab** course. It highlights object-oriented programming (OOP), multi-threaded database transactions with JDBC, MVC architectural patterns, and desktop UI styling with JavaFX.

---

## 🎯 Purpose & Problem Statement

### Why It Exists
Libraries handle hundreds of book checkouts, returns, and inventory updates daily. Traditional manual register tracking leads to unreturned materials, lost inventory, and inefficient catalog searches. This system provides a digital desktop solution for librarians to automate cataloging and borrowing workflows.

### What It Solves
- **Automated Loan & Return Tracking:** Automatically calculates due dates, tracks overdue books, and calculates late penalties.
- **Fast Catalog Searching:** Real-time search by ISBN, title, author, or genre using optimized MySQL queries.
- **Automated PDF Receipt & Reporting:** Generates loan agreements and inventory reports using the iText PDF engine.

---

## 💡 Key Insights & Architecture

- **MVC Architecture:** Decouples the presentation layer (FXML & JavaFX controllers), business entities (Models), and persistence logic (DAO / JDBC).
- **Relational Integrity (`database/schema.sql`):** Fully normalized MySQL database schema with foreign key constraints, cascading updates, and indexing on frequent search queries.
- **PDF Report Generator:** Integrated iText PDF 5.5 to export formatted transaction receipts and library inventory reports.
- **JSON Serialization:** Uses Google Gson for configuration persistence and data interchange.
- **Self-Contained Bundling:** Bundles native JavaFX SDK libraries and custom launcher scripts (`launch.bat`) for easy cross-system evaluation.

---

## 🛠️ Tech Stack & Dependencies

- **Language:** Java 25 (OpenJDK)
- **GUI Toolkit:** JavaFX 25.0.1 (FXML & CSS styling)
- **Database:** MySQL 8.0 with MySQL Connector/J
- **PDF Generation:** iText PDF 5.5.13.3
- **Data Serialization:** Google Gson 2.10.1
- **Build & Packaging:** Apache Maven & Windows Batch Launcher

---

## 🚀 Getting Started

### Prerequisites
Make sure you have installed:
- `Java Development Kit (JDK) >= 21` (Tested on JDK 25)
- `MySQL Server >= 8.0`

### Database Setup
1. Open MySQL Workbench or terminal:
```sql
CREATE DATABASE library_db;
USE library_db;
SOURCE database/schema.sql;
```

### Running the Application

```bash
# 1. Clone the repository
git clone https://github.com/shawkath646/academic-java-library-management-system.git
cd academic-java-library-management-system

# 2. Run using the bundled launcher (Windows)
launch.bat

# Or run using Maven:
mvn clean compile javafx:run
```

---

## 🗂️ Project Structure

```
academic-java-library-management-system/
├── database/
│   └── schema.sql            # MySQL table schemas & sample seed data
├── launch.bat                # Windows standalone execution script
├── lib/                      # Bundled JavaFX SDK & external JARs
│   ├── gson/
│   ├── itext/
│   └── javafx-sdk-25.0.1/
├── src/                      # Java source code (MVC architecture)
├── pom.xml                   # Maven build configuration
└── README.md
```

---

## 🤝 Contributing & Support

Because this repository contains personal academic coursework, unsolicited pull requests will not be merged. Issues and discussions are welcome on the [Issue Tracker](https://github.com/shawkath646/academic-java-library-management-system/issues).

---

## 📄 License

Distributed under the [MIT License](LICENSE). See `LICENSE` for more information.

---

<!-- BRANDING FOOTER -->
<div align="center">
  <sub>Engineered by</sub><br/>
  <strong><a href="https://shawkath646.dev">Shawkat Hossain Maruf</a></strong>
  <br/><br/>
  <sub>A product of</sub><br/>
  <a href="https://clouburstlab.com" target="_blank" rel="noopener noreferrer">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://assets.clouburstlab.com/branding/icon_dark.png">
      <source media="(prefers-color-scheme: light)" srcset="https://assets.clouburstlab.com/branding/icon_light.png">
      <img alt="clouburstlab" src="https://assets.clouburstlab.com/branding/icon_light.png" width="230">
    </picture>
  </a>
</div>
