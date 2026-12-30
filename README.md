# University Grade Management System

![Java](https://img.shields.io/badge/Java-22-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Maven](https://img.shields.io/badge/Apache-Maven-C71A36?style=flat-square&logo=apachemaven&logoColor=white)
![OOP](https://img.shields.io/badge/Programming-OOP-blue?style=flat-square)
![CLI](https://img.shields.io/badge/Interface-CLI-green?style=flat-square)

## Overview

University Grade Management System is a Java-based
academic project designed to manage students, courses,
grades, and academic performance information.

The application allows users to register students,
manage courses, enter and update grades, calculate
academic averages, and identify the highest-performing
and lowest-performing students.

The project demonstrates object-oriented programming,
data structures, statistical calculations, input
validation, and file handling.

## Features

- Student registration and information management.
- Course registration with credit values.
- Grade entry and modification.
- Formatted grade table display.
- Individual student average calculation.
- Course average calculation.
- Highest-performing student identification.
- Lowest-performing student identification.
- Dynamic addition of students and courses.
- Automatic resizing of grade data structures.
- Saving and loading academic data.
- Basic numerical input validation.

## Technologies Used

- Java 22
- Apache Maven
- IntelliJ IDEA
- Object-Oriented Programming
- Java Arrays
- Java I/O
- Command-Line Interface

## Project Structure

```text
school-managment/
└── school-managment/
    ├── pom.xml
    ├── advanced-grades.txt
    └── src/
        └── main/
            └── java/
                └── org/
                    └── school/
                        ├── Student.java
                        ├── Course.java
                        └── GradeManager.java
```

## Class Responsibilities

| Class | Responsibility |
|---|---|
| Student.java | Represents student information, including ID, name, age, and email. |
| Course.java | Represents course information, including ID, title, and credits. |
| GradeManager.java | Manages application operations, grades, academic statistics, and file persistence. |

## Data Structures

The application uses arrays to store student
and course objects.

A two-dimensional integer array is used to
represent grades:

    grades[student][course]

Each row represents a student, and each column
represents a course.

When new students or courses are added, the
grade matrix is resized while preserving
existing grade values.

## Academic Performance Analysis

The application provides the following calculations:

### Student Average

    Student Average = Sum of Student Grades / Number of Courses

### Course Average

    Course Average = Sum of Course Grades / Number of Students

### Student Performance Comparison

The system compares student averages to identify
the highest-performing and lowest-performing students.

The current implementation uses arithmetic averages
without weighting grades by course credits.

## Application Menu

```text
=== UNIVERSITY GRADE SYSTEM ===

1. Enter Grades
2. Display Grades
3. Student Average
4. Course Average
5. Best/Worst Student
6. Add Student
7. Add Course
8. Update Grade
9. Save Data
10. Exit
```

## How It Works

1. The application attempts to load existing academic data.
2. If no valid saved data is available, a new system
   configuration is created.
3. Students and courses are registered.
4. Grades are entered into the grade matrix.
5. Academic averages and performance statistics
   are calculated.
6. Students, courses, and grades can be updated
   during the application session.
7. Academic information can be saved to a text file.

## Getting Started

### Prerequisites

- Java Development Kit (JDK) 22
- Apache Maven

### Installation

1. Download the repository using Code > Download ZIP.
2. Extract the downloaded archive.
3. Open the inner school-managment directory
   containing pom.xml.
4. Compile the project:

```bash
mvn compile
```

5. Run the application:

```bash
java -cp target/classes org.school.GradeManager
```

Alternatively, open the Maven project in IntelliJ IDEA
and run the main method in GradeManager.java.

## File Persistence

The application uses advanced-grades.txt to store:

- Student records
- Course information
- Course credits
- Grade matrix

Saved data can be loaded automatically when
the application starts.

## Concepts Demonstrated

- Object-Oriented Programming
- Classes and Objects
- Encapsulation
- One-Dimensional and Two-Dimensional Arrays
- Dynamic Array Resizing
- Data Management
- Statistical Calculations
- Exception Handling
- Input Validation
- File Reading and Writing

## Future Improvements

- Graphical user interface.
- Database integration.
- Automated unit testing.
- Improved text input handling.
- Grade range and email validation.
- Credit-weighted grade averages.
- Improved handling of missing grades.
- User authentication and role-based access control.
- Secure storage of academic records.

## Disclaimer

This application is an educational software project.
It is not intended for storing real student records
without appropriate security and privacy controls.
## Portfolio

**Ada Dudumi**

MSc Student in Information Security

Faculty of Economics, University of Tirana

[GitHub Profile](https://github.com/adadudumi25-art)
