# CampusFix - Smart Campus Maintenance & Issue Reporting System

### Project Description
CampusFix is a Java-based desktop application designed to simplify the reporting and management of campus maintenance concerns. Students and staff can submit issue reports by providing their name, building and room location, issue category, and description, with an optional photo attachment. Each report receives a unique Report ID that can be used to track its status.

Administrators can review, search, filter, update, and delete reports through a graphical dashboard. The system also provides live summaries and charts based on the reports currently stored in memory. CampusFix features a dark blue glassmorphism interface with a clear background wallpaper, semi-transparent foreground panels, rounded report cards, and customizable panel opacity.

***The project aims to improve communication between campus reporters and administrators through an organized maintenance reporting process.***
---

### Object-Oriented Programming (OOP) Concepts Applied
The code excerpts below are taken from the current graphical version of Main.java and formatted for readability.
### Encapsulation

**Where:** User and Report Classes

**Encapsulation** To protects object attributes by declaring them private. Getter methods provide access to values, while setStatus() validates a new status before assigning it.

```java
static class Report {
    private int id;
    private String reporter;
    private String status;

    public int getId() {
        return id;
    }

    public String getStatus() {
        return status;
    }

    public void setStatus(String status) {
        for (String validStatus : REPORT_STATUSES) {
            if (validStatus.equalsIgnoreCase(status)) {
                this.status = validStatus;
                return;
            }
        }

        throw new IllegalArgumentException("Invalid report status.");
    }
}
```

The `Report` class protects its data by declaring fields as private.

---

### Inheritance

**Where:** Reporter and Admin Classes

**Inheritance** is demonstrated by allowing the `Reporter` and `Admin` classes to inherit common attributes and methods from the `User` class.

```java
static class Reporter extends User {

    public Reporter(String displayName) {
        super(displayName);
    }

    @Override
    public void openMenu() {
        reporterMenu();
    }
}

static class Admin extends User {

    public Admin(String displayName) {
        super(displayName);
    }

    @Override
    public void openMenu() {
        adminMenu();
    }
}
```

Both `Reporter` and `Admin` inherit functionalities from the `User` class.

---

### Abstraction

**Where:** User Abstract Class

**Abstraction** is demonstrated through the use of the abstract `User` class.

```java
static abstract class User {

    private String displayName;

    public User(String displayName) {
        this.displayName = displayName;
    }

    public abstract void showWelcome();

    public abstract void openMenu();
}
```

The `User` class serves as a blueprint for all user types in the system.

---

### Polymorphism

**Where:** Reporter and Admin Classes

**Polymorphism** is demonstrated through method overriding and parent class references.
```java
@Override
public void showWelcome() {
    System.out.println("\nWelcome, " + getDisplayName() + "!");
    System.out.println("You can submit an issue or check its status.");
}

@Override
public void showWelcome() {
    System.out.println("\nWelcome, " + getDisplayName() + "!");
    System.out.println("You have access to the Admin Dashboard.");
}
```

```java
User reporterUser = new Reporter("Campus Reporter");
reporterUser.showWelcome();

User loggedInUser = adminUser;
loggedInUser.showWelcome();
```

The same `User` reference can represent different object types.

---

# Program Structure

The CampusFix System follows an Object-Oriented Programming (OOP) architecture composed of five main classes that work together to manage campus issue reporting and maintenance monitoring.

---

### Main Class

The `Main` class serves as the entry point of the application. It controls program execution, menu navigation, user interaction, and report management operations.

```java
public class Main {

    private static final Scanner input = new Scanner(System.in);

    private static final ArrayList<Report> reports =
            new ArrayList<>();

    public static void main(String[] args) {

        int choice;

        do {

            System.out.println("\nMAIN MENU");
            System.out.println("1. Reporter");
            System.out.println("2. Admin");
            System.out.println("3. Exit");

            choice = readInt("Choose your role: ");

        } while (choice != 3);
    }
}
```

---

### User Class (Abstract Class)

The `User` class acts as the parent class for all user types in the system. It contains shared attributes and abstract methods that are inherited and implemented by child classes.

```java
static abstract class User {

    private String displayName;

    public User(String displayName) {
        this.displayName = displayName;
    }

    public String getDisplayName() {
        return displayName;
    }

    public abstract void showWelcome();

    public abstract void openMenu();
}
```

---

### Reporter Class

The `Reporter` class extends the `User` class and represents users who submit issue reports and check report statuses.

```java
static class Reporter extends User {

    public Reporter(String displayName) {
        super(displayName);
    }

    @Override
    public void showWelcome() {
        System.out.println("\nWelcome, "
                + getDisplayName() + "!");
    }

    @Override
    public void openMenu() {
        reporterMenu();
    }
}
```

---

### Admin Class

The `Admin` class extends the `User` class and provides administrative functionalities for managing issue reports.

```java
static class Admin extends User {

    public Admin(String displayName) {
        super(displayName);
    }

    @Override
    public void showWelcome() {
        System.out.println("\nWelcome, "
                + getDisplayName() + "!");
    }

    @Override
    public void openMenu() {
        adminMenu();
    }
}
```

---

### Report Class

The `Report` class represents an individual issue report submitted by users. It stores report information including the report ID, reporter name, location, category, description, and status.

```java
static class Report {

    private int id;
    private String reporter;
    private String location;
    private String category;
    private String description;
    private String status;

    public Report(int id,
                  String reporter,
                  String location,
                  String category,
                  String description) {

        this.id = id;
        this.reporter = reporter;
        this.location = location;
        this.category = category;
        this.description = description;
        this.status = REPORT_STATUSES[0];
    }
}
```
---

### How to Run the Program

### Requirements

Before running the CampusFix System, make sure you have the following:

- Internet connection
- A web browser
- An online Java compiler or Java IDE
- Java Development Kit (JDK) if running locally

### Step-by-Step Procedure

### Step 1: Open a Java Compiler

Open your preferred Java compiler or Integrated Development Environment (IDE), such as OnlineGDB, Replit, Eclipse, NetBeans, or IntelliJ IDEA.

### Step 2: Create a Java File

Create a new Java file and name it:

```text
Main.java
```

### Step 3: Copy the Source Code

Copy the complete CampusFix source code from the repository.

### Step 4: Paste the Source Code

Paste the copied source code into the Java editor.

### Step 5: Save the File

Save the Java file before compiling and running the program.

### Step 6: Compile and Run

Click the **Run** button or execute the program using your IDE's run function.

### Step 7: Access the Main Menu

Once the program starts successfully, the Main Menu will be displayed.

```text
1. Reporter
2. Admin
3. Exit
```

### Step 8: Select Your Role

Choose whether to access the system as a Reporter or an Administrator.

### Step 9: Use the Available Features

Reporter users can:

- Submit issue reports
- Check report status

Administrator users can:

- View all reports
- Search reports by ID
- Update report status
- Delete reports
- View report summaries

### Step 10: Exit the Program

Select the Exit option from the Main Menu to terminate the application.

---
# Sample Output

## Main Menu

```text
======================================
          CAMPUSFIX SYSTEM
======================================

MAIN MENU
1. Reporter
2. Admin
3. Exit

Choose your role:
```

---

## Reporter Menu

```text
========== REPORTER MENU ==========

1. Submit an Issue Report
2. Check Report Status
3. Back to Main Menu

Enter your choice:
```

---

## Submit Issue Report

```text
========== SUBMIT ISSUE REPORT ==========

Reporter name: Shane
Campus location: ICT Building

Available Issue Categories:

1. Electrical
2. Plumbing
3. Cleanliness
4. Other

Choose issue category: 1

Issue description: Broken classroom light

Report submitted successfully!

Your Report ID is: 1
Status: Pending

Please save your Report ID.
```

---

## Check Report Status

```text
========== CHECK REPORT STATUS ==========

Enter your Report ID: 1

Report ID: 1
Location: ICT Building
Category: Electrical
Status: Pending
```

---

## Admin Login

```text
========== ADMIN LOGIN ==========

Username: Trixie
Password: ********

Login successful!
```

---

## Admin Dashboard

```text
========== ADMIN DASHBOARD ==========

1. View All Reports
2. Search Report by ID
3. Update Report Status
4. Delete a Report
5. View Report Summary
6. Logout

Enter your choice:
```

---

## View Report Summary

```text
========== REPORT SUMMARY ==========

Total reports: 5
Pending: 2
In Progress: 1
Resolved: 2
```

---


### Author and Acknowledgement

| Name | Role |
|------|------|
| Catapang, Janelle M. | Front-End Developer |
| De Ocampo, Shane Trixie L. | Lead Programmer |
| Lopez, John Benedick S. | Back-End Developer |
| Villalovos, Wendy L. | Documentation and Quality Tester |

We would like to thank everyone who supported and contributed to the development of the CampusFix System. Your guidance, encouragement, and feedback helped make this project possible.

We are also grateful to our team members for their hard work, cooperation, and dedication throughout the project.

---

### Future Enhancements

The following improvements may be considered for future versions:

- Develop a graphical user interface (GUI).
- Integrate a database for permanent report storage.
- Add email or SMS notifications for report updates.
- Provide more advanced report filtering and searching.
- Add administrator account management.
- Allow users to view their previous submitted reports.
- Improve the overall design and usability of the system.
