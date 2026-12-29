# Hospital Management System

A simple Java console application for managing hospital information. It displays patients, doctors, departments and appointments, and allows the user to search people by ID, add patient charges, pay bills and update doctor specializations.

The project demonstrates object-oriented programming (OOP): encapsulation, inheritance, polymorphism, interfaces, association, aggregation and composition.

## Project structure

| File | Description |
| --- | --- |
| `Person.java` | Base class with an automatically generated ID, name and age. |
| `Patient.java` | Patient information, diagnosis and billing balance. |
| `Doctor.java` | Doctor information, specialization and salary. |
| `Billable.java` | Interface for adding charges and paying bills. |
| `Department.java` | A department containing references to doctors. |
| `Appointment.java` | An appointment connecting a patient and a doctor. |
| `AppointmentDetails.java` | The appointment date, time and room. |
| `Main.java` | Program entry point and interactive menu. |

## How to run

**Requirements:** Java Development Kit (JDK) 11 or newer. No external libraries are required.

Open Terminal in the project folder and run:

```bash
javac *.java
java Main
```

Alternatively, open the project in IntelliJ IDEA, open `Main.java` and run its `main` method.

Choose an option by entering its number:

| Option | Action |
| --- | --- |
| 1 | Display patients |
| 2 | Display doctors |
| 3 | Display departments |
| 4 | Display appointments |
| 5 | Find a person by ID |
| 6 | Add a patient charge |
| 7 | Pay a patient bill |
| 8 | Update a doctor's specialization |
| 0 | Exit |

Example: enter `6`, patient ID `1` and amount `1500` to increase the initial balance from 5000 to 6500.

## UML class diagram

![Hospital UML class diagram](docs/UML-class-diagram.png)

- **Inheritance:** Patient and Doctor extend Person.
- **Interface realization:** Patient implements Billable.
- **Association:** Appointment references an existing Patient and Doctor.
- **Aggregation:** Department contains Doctor references; doctors can exist independently of departments.
- **Composition:** Appointment creates and owns its own AppointmentDetails instance.

## Testing

Compile and run the additional domain tests:

```bash
javac -d . *.java tests/HospitalTest.java
java HospitalTest
```

Run the recorded menu test:

```bash
java Main < docs/menu-test-input.txt
```

- [Test evidence and results](docs/test-evidence.md)
- [Domain test output](docs/domain-test-output.txt)
- [Menu test output](docs/menu-test-output.txt)

The project uses sample data stored in arrays. Changes exist only while the program is running and are reset when the program is restarted. It does not use a database.
