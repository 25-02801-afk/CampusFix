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

**Inheritance** Both classes extend User, inheriting its name attribute through the parent constructor and implementing role-specific behavior.

```java
class Reporter extends User {
    Reporter(String name) {
        super(name);
    }
    boolean admin() { return false; }
    String[] menu() {
        return new String[]{"Dashboard", "New report", "Track report"};
    }
    void openMenu() { showPage("Dashboard"); }
}

class Admin extends User {
    Admin() {
        super("Administrator");
    }
    boolean admin() { return true; }
    String[] menu() {
        return new String[]{"Dashboard", "Reports", "Search report", "Analytics"};
    }
    void openMenu() { showPage("Dashboard"); }
}
```

Both `Reporter` and `Admin` inherit functionalities from the `User` class.

---

### Abstraction

**Where:** User Abstract Class

**Abstraction** The abstract class defines the common structure and required behavior of system users without specifying how each role implements that behavior.

```java
abstract class User {
    private final String name;

    User(String name) {
        this.name = name;
    }

    String name() { return name; }
    abstract boolean admin();
    abstract String[] menu();
    abstract void openMenu();
}
```

The `User` class serves as a blueprint for all user types in the system.

---

### Polymorphism

**Where:** login(User u) and the role-specific methods

**Polymorphism** The application accepts either a Reporter or an Admin through the same User parameter. At runtime, the role determines which menu and dashboard are displayed through overridden methods such as admin() and menu().
```java
login(User u) and the role-specific methods

void login(User u) {
    user = u;
    filter = "All reports";
    query = "";
    categoryFilter = "All categories";
    u.openMenu();
}
```
---

# Program Structure

The CampusFix System follows an Object-Oriented Programming (OOP) architecture composed of five main classes. It also uses supporting Java Swing components for the graphical user interface. All classes are contained in Main.java.

---

### Main Class

The Main class serves as the entry point of the application. It initializes the graphical interface and controls navigation, authentication, report management, and analytics.
```java
public static void main(String[] args) {
    if (Arrays.asList(args).contains("--self-test")) {
        selfTest();
        return;
    }
    SwingUtilities.invokeLater(() -> {
        Main a = new Main();
        a.demo = Arrays.asList(args).contains("--demo");
        if (a.demo) a.seed();
        a.start(args);
    });
}
```
SwingUtilities.invokeLater() starts the interface on Swing's event dispatch thread. The optional demo argument loads fictional records for presentation.

---

### User Class (Abstract Class)

The User class acts as the parent class of all user types. It defines shared user information and abstract methods for role-specific behavior.

```java
abstract class User {
    private final String name;

    User(String name) {
        this.name = name;
    }

    String name() { return name; }
    abstract boolean admin();
    abstract String[] menu();
    abstract void openMenu();
}
```

---

### Reporter Class

The Reporter class extends User and provides access to the reporter dashboard, issue submission, and report tracking.

```java
class Reporter extends User {
    Reporter(String name) {
        super(name);
    }
    boolean admin() { return false; }
    String[] menu() {
        return new String[]{"Dashboard", "New report", "Track report"};
    }
    void openMenu() { showPage("Dashboard"); }
}
```

---

### Admin Class

The Admin class extends User and provides access to the administrative dashboard, report management, search, and analytics.

```java
class Admin extends User {
    Admin() {
        super("Administrator");
    }
    boolean admin() { return true; }
    String[] menu() {
        return new String[]{"Dashboard", "Reports", "Search report", "Analytics"};
    }
    void openMenu() { showPage("Dashboard"); }
}
```

---

### Report Class

The Report class represents an individual issue report and stores its identification number, reporter, building and room location, category, description, date, status, and optional photo.

```java
static class Report {
    private final int id;
    private final String reporter, location, category, description;
    private final LocalDateTime created;
    private String status = STATUSES[0];
    private File photo;

    Report(int id, String reporter, String location,
           String category, String description, LocalDateTime created) {
        this.id = id;
        this.reporter = reporter;
        this.location = location;
        this.category = category;
        this.description = description;
        this.created = created;
    }

    int getId() { return id; }
    String getStatus() { return status; }

    void setStatus(String value) {
        for (String s : STATUSES) {
            if (s.equals(value)) {
                status = s;
                return;
            }
        }
        throw new IllegalArgumentException("Invalid status");
    }
}
```
The report ID is an integer internally and displayed in a readable format such as CF-0001. Photo evidence is stored as a reference to a local file.

---

### How to Run the Program

### Requirements

Before running the CampusFix System, make sure you have the following:

- Java Development Kit (JDK) 17 or later.
- A graphical desktop environment (Windows, macOS, or Linux with a desktop session).
- VS Code with the Extension Pack for Java recommended for editing, or another Java IDE.
- No external libraries, database, web browser, or internet connection required to run the application after Java is installed.

### Step-by-Step Procedure

### Step 1: Download or clone the project and extract it if necessary.

Download the file with ready code 

### Step 2: Create a Java File

Open VS Code and select File > Open Folder. Choose the folder containing Main.java.

```text
Main.java
```

### Step 3: Create a exactly file name

Ensure the source filename is exactly Main.java, not Main (1).java.

### Step 4: Open Terminal > New Terminal and verify the Java installation:

Paste the copied that to test
java -version
javac -version

### Step 5: Compile the source file:

javac -encoding UTF-8 Main.java

### Step 6: Compile and Run

java Main

### Step 7: Select a role on the graphical welcome screen.

To start with 12 fictional reports for a classroom presentation:
java Main --demo

### Step 8: Select Your Role

Choose whether to access the system as a Reporter or an Administrator.

```text
Select role to login
1. Reporter
2. Admin
```

### Step 9: Use the Available Features

Reporter users can:

- Submit an issue reports
- Check report status
- new report (report name), (Issue category), (Building and room Location), (Issue description), and (optional picture)
- track report

Administrator users can:

- Dashboard 
- Search reports by ID
- Update report status
- search report
- Analytics

### Step 10: Exit the Program

Select the Logout option from the Main Menu to exit.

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

Reporter name: Trixie
Campus location: ICT Building

Available Issue Categories:

1. Electrical
2. Plumbing
3. Cleanliness
4. Other

Choose issue category: Electrical

Issue description: Wrapped wire

Report submitted successfully!

Your Report ID is: #CF0001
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

Dashboard
Report
search report
Analytics
Logout

Enter your choice: Dashboard
```

<img width="1828" height="920" alt="image" src="https://github.com/user-attachments/assets/c6869ee4-29da-446b-a6a6-143f0ec68e34" />


---

## 

```text
========== REPORT SUMMARY ==========
```
<img width="1817" height="902" alt="image" src="https://github.com/user-attachments/assets/57b3c8c4-4d9f-4bd9-bf1d-fd93c4cbbb63" />

---

========== ANALYTICS ==========

<img width="1806" height="951" alt="image" src="https://github.com/user-attachments/assets/ba622d2b-b6ce-4a6c-a662-22f2087e9cb6" />

---

### Scope and Limitations

- Reports are stored in an ArrayList in memory. Closing the application clears the records, and IDs restart on a fresh launch.
- Reporter access is name-based; tracking is by report ID, not a verified personal account.
- The application is standalone and local; reports are not synchronized across devices.
- Attached photos are referenced by their local file path and may become unavailable if moved or deleted.
- Wallpaper, opacity, and dashboard notes are not persisted between application runs.
- Administrator authentication is demonstration-level; the application is not intended for production use with sensitive information.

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

- Integrate a database for permanent report storage and persistent report IDs.
- Implement secure reporter and administrator account management with proper authorization and password hashing.
- Enable users to view their own previously submitted reports through authenticated accounts.
- Add email or SMS notifications for report status changes.
- Support centralized access across multiple campus devices.
- Add persistent image storage, appearance preferences, and dashboard notes.
- Introduce maintenance assignment, priority levels, and audit history.
