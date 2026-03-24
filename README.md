# Oops-Module4
# Ex.No:4(A) EXCEPTION HANDLING

## QUESTION:
If an Integer object is set to null, and you attempt to call .toString() on it, what happens? How can you prevent your code from throwing an exception in such cases?

## AIM:
To write a Java program that demonstrates how a NullPointerException occurs when accessing methods on a null Integer object, and how to handle it using a try–catch block.

## ALGORITHM :
1. Start the program.
2. Create a Scanner object to read an integer input from the user.
3. Read an integer value input.
4. If the input is 0, assign null to the Integer object num; otherwise assign the input value.
5. Use a try block to call num.toString():
   - If num is not null, print its string representation.
   - If num is null, a NullPointerException will be thrown.
6. Catch the NullPointerException and print "Null Integer".
7. Close the scanner.
8. End the program.

## PROGRAM:
  ```
/*
Program to implement a conditional statement using Java
Developed by: Harshada P K
RegisterNumber:  212224060097
*/
```

## SOURCE CODE:
```
import java.util.*;
public class main
{
    public static void main(String[] args)
    {
        Scanner input=new Scanner(System.in);
        while(input.hasNextInt())
        {
            int val=input.nextInt();
            Integer num;
            if(val==0)
            {
                num=null;
                System.out.println("Null Integer");
            }
            else
            {
                num=val;
                System.out.println(num.toString());
            }
        }
    }
}

```

## OUTPUT:
<img width="577" height="285" alt="image" src="https://github.com/user-attachments/assets/e1148027-987e-4477-a256-da7386dad2c1" />

## RESULT:
The program successfully demonstrates how invoking a method on a null `Integer` object triggers a `NullPointerException`, and shows how the exception can be caught and handled gracefully by printing `"Null Integer"`.


# Ex.No:4(B)  IMPLEMENT SOLID PRINCIPLES IN JAVA PROGRAM 

## QUESTION:
At an international airport, only one Radar Control Tower exists. This tower is responsible for handling all flight communications regardless of how many flights are coming in. Each incoming flight must contact this tower to register its approach.

To ensure safety and consistency, all flights must communicate with the same instance of the tower. If multiple towers are created, it may lead to inconsistent instructions — a huge risk in aviation.

Your task is to simulate this system using the Singleton pattern.

**Key Hint (Hidden in Story):**
Only one control tower object should exist.

Every flight contacting it should register its name.

You should log the order of flights that contacted the tower.

## Input Format:
First line: Integer n – number of incoming flights

Next n lines: Each line contains the flight name.

## Output Format:
For each flight, print:

`[FlightName] registered with Radar Control Tower. Total Flights: [count]`

## AIM:
To simulate an airport Radar Control Tower system using the **Singleton design pattern**, ensuring that all incoming flights communicate with the same single instance of the control tower.

## ALGORITHM :
1. Create a `RadarControlTower` class.
2. Declare a private static instance variable to hold the single tower object.
3. Make the constructor **private** to prevent external instantiation.
4. Implement the `getInstance()` method:
   - If the instance is `null`, create a new `RadarControlTower`.
   - Otherwise, return the existing instance.
5. Maintain a `flightCount` variable to track how many flights have registered.
6. Implement `registerFlight(String flightName)`:
   - Increment `flightCount`
   - Return the updated count.
7. In the `main` method:
   - Read the number of incoming flights `n`.
   - For each flight:
     - Read the flight name.
     - Get the single instance of the Radar Control Tower.
     - Register the flight.
     - Print:  
       `[FlightName] registered with Radar Control Tower. Total Flights: [count]`
8. End the program.

## PROGRAM:
 ```
/*
Program to implement a conditional statement using Java
Developed by: Harshada P K
RegisterNumber:  212224060097
*/
```
## SOURCE CODE:
```
import java.util.*;

class RadarControlTower {
    private static RadarControlTower instance;
    private int flightCount = 0;

    private RadarControlTower() {}

    public static RadarControlTower getInstance() {
        if (instance == null) {
            instance = new RadarControlTower();
        }
        return instance;
    }

    public int registerFlight(String flightName) {
        flightCount++;
        return flightCount;
    }
}

public class prog {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();
        sc.nextLine();  // consume newline

        for (int i = 0; i < n; i++) {
            String flight = sc.nextLine();
            RadarControlTower tower = RadarControlTower.getInstance();
            int total = tower.registerFlight(flight);
            System.out.println(flight + " registered with Radar Control Tower. Total Flights: " + total);
        }
    }
}
```

## OUTPUT:

<img width="1161" height="200" alt="image" src="https://github.com/user-attachments/assets/da246116-cf22-4787-b17d-917de4660a7a" />

## RESULT:

The program successfully demonstrates the **Singleton pattern** by ensuring that all flights use the same Radar Control Tower instance. It registers each flight in order and displays the current total number of flights handled by the tower.


# Ex.No:4(C)  COMPOSITION IN JAVA

## QUESTION:
Implement a system where a Library contains multiple Book objects. Each Book is created inside the Library. Books can't exist independently (Composition).

## AIM:
To write a Java program that demonstrates **composition**, where a `Library` contains multiple `Book` objects.  
The program should accept book details from the user, store them inside a `Library` object, and display all stored books.

## ALGORITHM :
1. Start the program.
2. Create a `Book` class with:
   - Private attributes: `title`, `author`
   - Constructor to initialize them
   - Method `getDetails()` returning formatted book details
3. Create a `Library` class that contains:
   - A `List<Book>` to store books
   - `addBook(title, author)` method to add a new book to the list
   - `showBooks()` method to print all books
4. In the `main` method:
   - Create a `Scanner` object
   - Create a `Library` object
   - Read integer `n` → number of books
   - Loop `n` times:
     - Read book title
     - Read author name
     - Add the book to the library
   - Call `library.showBooks()` to display all stored books
   - Close the scanner
5. End the program.

## PROGRAM:
 ```
/*
Program to implement a conditional statement using Java
Developed by: Harshada P K
RegisterNumber:  212224060097
*/
```

## SOURCE CODE:
```
import java.util.*;

public class CompositionExample {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        Library library = new Library();
        int n = sc.nextInt();
        sc.nextLine();
        for (int i = 0; i < n; i++) {
            String title = sc.nextLine();
            String author = sc.nextLine();
            library.addBook(title, author);
        }
        library.showBooks();
        sc.close();
    }
}

class Book {
    private String title;
    private String author;

    Book(String title, String author) {
        this.title = title;
        this.author = author;
    }

    String getDetails() {
        return "- " + title + " by " + author;
    }
}

class Library {
    private List<Book> books;

    Library() {
        books = new ArrayList<>();
    }

    void addBook(String title, String author) {
        books.add(new Book(title, author));
    }

    void showBooks() {
        System.out.println("Books in Library:");
        for (Book b : books)
            System.out.println(b.getDetails());
    }
}
```

## OUTPUT:
<img width="1065" height="589" alt="image" src="https://github.com/user-attachments/assets/d87a464b-6f1a-4759-a6f7-e74206df169a" />

## RESULT:
The program successfully demonstrates **composition** by creating a `Library` object that holds multiple `Book` objects. It reads book details from the user, stores them inside the library, and displays all the books in a structured format.


# Ex.No:4(D) DESIGN PATTERN - ABSTRACT FACTORY

## QUESTION:
You’re creating a cross-platform UI tool using the Abstract Factory pattern. Implement factories to create Button and Checkbox for "dark" and "light" themes. Let the user choose the theme, then generate UI components and display their types.

## AIM:
To implement the **Abstract Factory Design Pattern** in Java by creating UI components (Buttons and Checkboxes) for two different themes—Dark and Light.  
Based on user input, the appropriate factory should generate the correct themed UI elements.

## ALGORITHM :
1. Define two interfaces:
   - `Button` with method `render()`
   - `Checkbox` with method `render()`
2. Create concrete classes for **Dark** and **Light** themes:
   - `DarkButton`, `LightButton`
   - `DarkCheckbox`, `LightCheckbox`
3. Define the `UIFactory` interface with:
   - `createButton()`
   - `createCheckbox()`
4. Create concrete factories:
   - `DarkThemeFactory` implements `UIFactory`
     - Returns dark-themed button and checkbox
   - `LightThemeFactory` implements `UIFactory`
     - Returns light-themed button and checkbox
5. In the `main` method:
   - Read the theme name from user input.
   - If theme is `"dark"` → use `DarkThemeFactory`
   - If theme is `"light"` → use `LightThemeFactory`
   - Otherwise print `"Invalid theme"` and exit.
6. Use the chosen factory to:
   - Create a button and render it.
   - Create a checkbox and render it.
7. End the program.

## PROGRAM:
 ```
/*
Program to implement a conditional statement using Java
Developed by: Harshada P K
RegisterNumber:  212224060097
*/
```

## SOURCE CODE:
```
import java.util.Scanner;

interface Button
{ 
    void render();
}
interface Checkbox 
{ 
    void render();
}

class DarkButton implements Button 
{
    public void render()
    { 
        System.out.println("Dark Button created"); 
    }
}

class LightButton implements Button 
{
    public void render() 
    {
        System.out.println("Light Button created"); 
    }
}

class DarkCheckbox implements Checkbox
{
    public void render() 
    { 
        System.out.println("Dark Checkbox created"); 
    }
}

class LightCheckbox implements Checkbox
{
    public void render() 
    { 
        System.out.println("Light Checkbox created");
    }
}

interface UIFactory 
{
    Button createButton();
    Checkbox createCheckbox();
}

class DarkThemeFactory implements UIFactory
{
    public Button createButton()
    {
        return new DarkButton(); 
    }
    public Checkbox createCheckbox() 
    { 
        return new DarkCheckbox();
    }
}

class LightThemeFactory implements UIFactory 
{
    public Button createButton() 
    {
        return new LightButton();
    }
    public Checkbox createCheckbox() 
    {
        return new LightCheckbox(); 
    }
}

public class Main 
{
    public static void main(String[] args)
    {
        Scanner scanner = new Scanner(System.in);
        String theme = scanner.nextLine().toLowerCase();
        UIFactory factory;
        if (theme.equals("dark")) factory = new DarkThemeFactory();
        else if (theme.equals("light")) factory = new LightThemeFactory();
        else
        {
            System.out.println("Invalid theme");
            return;
        }
        factory.createButton().render();
        factory.createCheckbox().render();
    }
}
```

## OUTPUT:
<img width="692" height="278" alt="image" src="https://github.com/user-attachments/assets/cd0411f1-afc3-48cb-a31d-b10a027d9ae3" />

## RESULT:
The program successfully demonstrates the **Abstract Factory Pattern** by creating theme-specific UI components.  
Based on user input, the correct factory is selected, and it generates:

- A *Dark Button* and *Dark Checkbox* **or**
- A *Light Button* and *Light Checkbox*

Both components are rendered in the output according to the selected theme.

# Ex.No:4(E) DESIGN PATTERN  - BEHAVIOUR PATTERN

## QUESTION:
Create an MVC program for a School System where the DAO stores student info, controller fetches it, and view displays it.

## AIM:
To implement a simple **Student Management System** using the **MVC (Model–View–Controller)** architecture along with the **DAO (Data Access Object)** pattern, enabling student data storage, retrieval, and display based on roll number.

## ALGORITHM:
1. **Model Layer (Student Class)**
   - Create a `Student` class with private attributes:
     - `name`
     - `age`
     - `rollNo`
   - Provide getter methods for accessing values.

2. **DAO Layer**
   - Create a `StudentDAO` interface with methods:
     - `addStudent(Student student)`
     - `getStudentByRollNo(String rollNo)`
   - Implement this interface in `StudentDAOImpl`:
     - Maintain a `List<Student>` to store student objects.
     - Add students to the list.
     - Search for a student by roll number and return the matching object.

3. **View Layer**
   - Create `StudentView` class with method:
     - `displayStudent(Student student)`
   - If student exists, print the details.
   - If not, display `"Student not found."`

4. **Controller Layer**
   - Create `StudentController` with:
     - A reference to `StudentDAO`
     - A reference to `StudentView`
   - Provide methods:
     - `addStudent(Student student)` – sends object to DAO
     - `showStudent(String rollNo)` – retrieves student and passes to view for display

5. **Main Program**
   - Create DAO, View, and Controller objects.
   - Read `n` (number of students).
   - For each student:
     - Read name, age, roll number
     - Add student using controller
   - Read a roll number to search.
   - Call `controller.showStudent(rollNo)` to display the result.
   - End the program.

## PROGRAM:
  ```
/*
Program to implement a conditional statement using Java
Developed by: Harshada P K
RegisterNumber:  212224060097
*/
```

## SOURCE CODE:
```
import java.util.*;

// Model
class Student {
    private String name;
    private int age;
    private String rollNo;

    public Student(String name, int age, String rollNo) {
        this.name = name;
        this.age = age;
        this.rollNo = rollNo;
    }

    public String getName() { return name; }
    public int getAge() { return age; }
    public String getRollNo() { return rollNo; }
}

// DAO Interface
interface StudentDAO {
    void addStudent(Student student);
    Student getStudentByRollNo(String rollNo);
}

// DAO Implementation
class StudentDAOImpl implements StudentDAO {
    private List<Student> students = new ArrayList<>();

    public void addStudent(Student student) {
        students.add(student);
    }

    public Student getStudentByRollNo(String rollNo) {
        for (Student s : students) {
            if (s.getRollNo().equalsIgnoreCase(rollNo)) {
                return s;
            }
        }
        return null;
    }
}

// View
class StudentView {
    public void displayStudent(Student student) {
        if (student != null) {
            System.out.println("Student Details:");
            System.out.println("Name    : " + student.getName());
            System.out.println("Age     : " + student.getAge());
            System.out.println("Roll No : " + student.getRollNo());
        } else {
            System.out.println("Student not found.");
        }
    }
}

// Controller
class StudentController {
    private StudentDAO dao;
    private StudentView view;

    public StudentController(StudentDAO dao, StudentView view) {
        this.dao = dao;
        this.view = view;
    }

    public void addStudent(Student student) {
        dao.addStudent(student);
    }

    public void showStudent(String rollNo) {
        Student student = dao.getStudentByRollNo(rollNo);
        view.displayStudent(student);
    }
}

// Main (Test Case)
public class SchoolSystemMVC {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        StudentDAO dao = new StudentDAOImpl();
        StudentView view = new StudentView();
        StudentController controller = new StudentController(dao, view);

        int n = sc.nextInt();
        sc.nextLine(); // consume newline

        for (int i = 0; i < n; i++) {
            String name = sc.nextLine();
            int age = Integer.parseInt(sc.nextLine());
            String roll = sc.nextLine();
            controller.addStudent(new Student(name, age, roll));
        }

        String searchRollNo = sc.nextLine();
        controller.showStudent(searchRollNo);

        sc.close();
    }
}
```

## OUTPUT:
<img width="894" height="808" alt="image" src="https://github.com/user-attachments/assets/3a7fc0f2-8db2-471f-a7c7-94cbc84128cd" />

## RESULT:
The program successfully demonstrates the **MVC + DAO architecture** for managing student data. It stores multiple student records, retrieves a student based on roll number, and displays the result through the view component.


