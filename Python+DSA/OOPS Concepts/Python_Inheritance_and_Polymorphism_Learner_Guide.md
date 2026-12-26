# Python OOP: Inheritance and Polymorphism

A practical learner's guide with real-world examples and programming
tasks

## Learning outcomes

After completing this guide, you should be able to:

-   Explain inheritance and identify parent and child classes.
-   Reuse parent-class attributes and methods in a child class.
-   Initialize parent and child attributes using `super()`.
-   Override an inherited method in a child class.
-   Explain polymorphism using a real software-development example.
-   Write programs that use inheritance and polymorphism together.

------------------------------------------------------------------------

# Part 1: Inheritance in Python

## 1. What is inheritance?

Inheritance is an object-oriented programming concept in which one class
gets attributes and methods from another class.

The existing class is called the **parent class** or **base class**. The
new class is called the **child class** or **derived class**.

Think about an online learning platform. Both students and instructors
are users of the platform.

A student has a name, email address, and login functionality. An
instructor also has a name, email address, and login functionality.

Instead of writing the same details and methods separately in both
classes, create a common `User` parent class. Then create `Student` and
`Instructor` child classes that inherit from `User`.

This avoids duplicate code and makes your program easier to maintain.

## 2. Inheritance structure

``` text
                  User
              (Parent class)
             /             \
            /               \
       Student           Instructor
     (Child class)      (Child class)
```

Both child classes inherit the common features of `User`.

-   `Student` is a `User`.
-   `Instructor` is a `User`.

This is called an **IS-A relationship**.

![alt text](<Python Inheritance UML Class Diagram.png>)

## 3. A complete development-oriented example

The following example models users in a learning management system.

``` python
class User:
    def __init__(self, name, email, password):
        self.name = name
        self.email = email
        self.password = password

    def login(self):
        print(f"{self.name} logged in successfully.")

    def logout(self):
        print(f"{self.name} logged out.")

    def display_profile(self):
        print("Name:", self.name)
        print("Email:", self.email)


class Student(User):
    def __init__(self, name, email, password, roll_no, course):
        super().__init__(name, email, password)
        self.roll_no = roll_no
        self.course = course

    def enroll(self):
        print(f"{self.name} enrolled in {self.course}.")

    def attend_class(self):
        print(f"{self.name} is attending the class.")


class Instructor(User):
    def __init__(self, name, email, password, employee_id, subject):
        super().__init__(name, email, password)
        self.employee_id = employee_id
        self.subject = subject

    def create_course(self):
        print(f"{self.name} created a {self.subject} course.")

    def upload_material(self):
        print(f"{self.name} uploaded study material.")


student1 = Student(
    "Rahul",
    "rahul@example.com",
    "rahul123",
    101,
    "Python Programming"
)

instructor1 = Instructor(
    "Mahesh",
    "mahesh@example.com",
    "mahesh123",
    5001,
    "Python Programming"
)

print("STUDENT")
student1.display_profile()
student1.login()
student1.enroll()
student1.attend_class()

print("\nINSTRUCTOR")
instructor1.display_profile()
instructor1.login()
instructor1.create_course()
instructor1.upload_material()
```

### Expected output

``` text
STUDENT
Name: Rahul
Email: rahul@example.com
Rahul logged in successfully.
Rahul enrolled in Python Programming.
Rahul is attending the class.

INSTRUCTOR
Name: Mahesh
Email: mahesh@example.com
Mahesh logged in successfully.
Mahesh created a Python Programming course.
Mahesh uploaded study material.
```

> Learning note: This is a teaching example. Real applications should
> never store plain-text passwords. They should store securely generated
> password hashes.

![alt text](<UML Inheritance_ User, Student, Instructor.png>)

## 4. Understand the parent class

``` python
class User:
    def __init__(self, name, email, password):
        self.name = name
        self.email = email
        self.password = password

    def login(self):
        print(f"{self.name} logged in successfully.")
```

Here, `User` is the parent class.

It defines information and behaviour shared by different types of users.

-   `name`, `email`, and `password` are instance attributes.
-   `login()` is an instance method.
-   `__init__()` initializes an object when you create it.

The parent class contains the common functionality. The child classes
inherit it.

## 5. Create a child class

``` python
class Student(User):
    pass
```

The name `User` inside the parentheses tells Python that `Student`
inherits from `User`.

Now create a student object:

``` python
student1 = Student("Rahul", "rahul@example.com", "rahul123")
```

Although `Student` does not define an `__init__()` method, Python uses
the inherited constructor from `User`.

You can access the inherited attributes and method:

``` python
print(student1.name)
print(student1.email)
student1.login()
```

Output:

``` text
Rahul
rahul@example.com
Rahul logged in successfully.
```

The `Student` object receives the parent's attributes and methods
through inheritance.

## 6. Add child-specific attributes and methods

A student needs information that an ordinary user does not need, such as
a roll number and enrolled course.

Add these inside the `Student` class:

``` python
class Student(User):
    def __init__(self, name, email, password, roll_no, course):
        super().__init__(name, email, password)
        self.roll_no = roll_no
        self.course = course

    def enroll(self):
        print(f"{self.name} enrolled in {self.course}.")
```

The child class now has:

**Inherited from `User`:**

-   `name`
-   `email`
-   `password`
-   `login()`
-   `logout()`
-   `display_profile()`

**Defined inside `Student`:**

-   `roll_no`
-   `course`
-   `enroll()`

A child class can reuse parent functionality and add its own
functionality.

## 7. Understand `super()`

`super()` gives you access to methods defined in the parent class
according to Python's method resolution order.

In this example, use `super().__init__()` to call the parent
constructor.

``` python
class User:
    def __init__(self, name, email):
        self.name = name
        self.email = email


class Student(User):
    def __init__(self, name, email, roll_no):
        super().__init__(name, email)
        self.roll_no = roll_no
```

When you create the object:

``` python
student1 = Student("Rahul", "rahul@example.com", 101)
```

Python follows these steps:

1.  It calls `Student.__init__()`.
2.  `super().__init__(name, email)` calls `User.__init__()`.
3.  The parent constructor initializes `name` and `email`.
4.  Execution returns to `Student.__init__()`.
5.  The child constructor initializes `roll_no`.

The object now has all three attributes.

``` python
print(student1.name)     # Rahul
print(student1.email)    # rahul@example.com
print(student1.roll_no)  # 101
```

### Why should you use `super()`?

Without `super()`, you might repeat the parent's initialization code:

``` python
class Student(User):
    def __init__(self, name, email, roll_no):
        self.name = name
        self.email = email
        self.roll_no = roll_no
```

This works for this small example, but it duplicates the parent's code.
If the parent constructor changes, you must update the child class too.

Using `super()` keeps the shared initialization in one place.

### What happens if you do not call `super()`?

If a child class defines its own `__init__()`, Python does not
automatically call the parent's `__init__()`.

For example:

``` python
class User:
    def __init__(self, name):
        self.name = name


class Student(User):
    def __init__(self, roll_no):
        self.roll_no = roll_no


student1 = Student(101)
print(student1.roll_no)  # 101
print(student1.name)     # AttributeError
```

`name` was never initialized because the child constructor did not call
the parent constructor.

## 8. Parent methods are available to child objects

Because `Student` inherits from `User`, a student object can call
methods defined in `User`.

``` python
student1.login()
student1.logout()
student1.display_profile()
student1.enroll()
```

The first three methods come from the parent class. The last method
belongs to the child class.

However, a student object does not automatically receive methods that
belong only to `Instructor`.

``` python
student1.create_course()
```

This raises an `AttributeError` because `create_course()` is not defined
in `Student` or its parent class.

## 9. Inheritance checklist

Before moving on, make sure you understand these points:

-   A parent class defines common attributes and methods.
-   A child class inherits from a parent class using
    `class Child(Parent):`.
-   A child object can access inherited public attributes and methods.
-   A child class can define additional attributes and methods.
-   If a child defines its own constructor and needs parent
    initialization, call `super().__init__()`.
-   Inheritance represents an IS-A relationship.

------------------------------------------------------------------------

# Part 2: Polymorphism in Python

## 10. What is polymorphism?

The word **polymorphism** means "many forms".

In Python, polymorphism allows you to use a common method name or
interface while different objects provide different behaviour.

For example, an e-commerce application supports UPI, credit card, and
net banking payments.

Each payment method performs a payment, but the steps differ.

Your application can call the same method, `process_payment()`, on
different payment objects. Each object runs its own implementation.

**Remember:** Same method call, different behaviour depending on the
object.

![alt text](<Polymorphism in Python Infographic.png>)

## 11. Development-oriented example: Payment processing

Imagine you are building an e-commerce application. Your checkout page
supports three payment methods:

-   UPI
-   Credit card
-   Net banking

Each payment method should provide a `process_payment()` method.

``` python
class Payment:
    def process_payment(self, amount):
        print("Processing payment...")


class UpiPayment(Payment):
    def process_payment(self, amount):
        print(f"₹{amount} paid successfully through UPI.")


class CardPayment(Payment):
    def process_payment(self, amount):
        print(f"₹{amount} paid successfully through Credit Card.")


class NetBankingPayment(Payment):
    def process_payment(self, amount):
        print(f"₹{amount} paid successfully through Net Banking.")


upi = UpiPayment()
card = CardPayment()
netbanking = NetBankingPayment()

payments = [upi, card, netbanking]

for payment in payments:
    payment.process_payment(2000)
```

### Expected output

``` text
₹2000 paid successfully through UPI.
₹2000 paid successfully through Credit Card.
₹2000 paid successfully through Net Banking.
```
![alt text](<Polymorphism in Python_ Payment Processing.png>)

## 12. Understand the code step by step

### Step 1: Define the parent class

``` python
class Payment:
    def process_payment(self, amount):
        print("Processing payment...")
```

`Payment` defines the common method name and its basic behaviour.

### Step 2: Override the method in the child classes

``` python
class UpiPayment(Payment):
    def process_payment(self, amount):
        print(f"₹{amount} paid successfully through UPI.")
```

`UpiPayment` inherits from `Payment` and defines its own version of
`process_payment()`.

This is called **method overriding**.

The other child classes override the same method with their own
implementations.

### Step 3: Create different objects

``` python
upi = UpiPayment()
card = CardPayment()
netbanking = NetBankingPayment()
```

Each variable refers to an object of a different class.

### Step 4: Store the objects in a list

``` python
payments = [upi, card, netbanking]
```

The list contains three different types of payment objects.

### Step 5: Call the same method

``` python
for payment in payments:
    payment.process_payment(2000)
```

The method call remains the same in every iteration.

Python checks the actual type of the object and executes the matching
overridden method.

  ---------------------------------------------------------------------------------------
  Object                  Method executed                         Behaviour
  ----------------------- --------------------------------------- -----------------------
  `upi`                   `UpiPayment.process_payment()`          Processes UPI payment

  `card`                  `CardPayment.process_payment()`         Processes card payment

  `netbanking`            `NetBankingPayment.process_payment()`   Processes net banking
                                                                  payment
  ---------------------------------------------------------------------------------------

This is polymorphism through method overriding.

## 13. What is method overriding?

Method overriding happens when a child class defines a method with the
same name as a method in its parent class.

Example:

``` python
class Notification:
    def send(self):
        print("Sending a notification...")


class EmailNotification(Notification):
    def send(self):
        print("Sending an email...")


class SMSNotification(Notification):
    def send(self):
        print("Sending an SMS...")


email = EmailNotification()
sms = SMSNotification()

email.send()
sms.send()
```

Output:

``` text
Sending an email...
Sending an SMS...
```

Both child classes override the parent's `send()` method.

When you call `send()`, Python executes the implementation belonging to
the actual object.

## 14. Why is polymorphism useful in software development?

Imagine your e-commerce application introduces wallet payments.

You can add a new class:

``` python
class WalletPayment(Payment):
    def process_payment(self, amount):
        print(f"₹{amount} paid successfully through Wallet.")
```

Then add a new object to the existing list:

``` python
payments.append(WalletPayment())
```

The same loop processes the new payment type:

``` python
for payment in payments:
    payment.process_payment(2000)
```

You do not need to write a separate loop for every payment method.

This makes the code easier to extend and maintain.

> In a real payment application, each payment implementation must also
> validate the transaction, communicate with a trusted payment provider,
> handle failures, and verify the payment result. The example above
> demonstrates the OOP structure, not a production payment integration.

## 15. Polymorphism without inheritance

Python also supports polymorphism through duck typing.

Different objects do not need to inherit from the same parent class.
They only need to provide the method your code expects.

``` python
class PDFReport:
    def export(self):
        print("Exporting PDF report...")


class ExcelReport:
    def export(self):
        print("Exporting Excel report...")


class CSVReport:
    def export(self):
        print("Exporting CSV report...")


def generate_report(report):
    report.export()


generate_report(PDFReport())
generate_report(ExcelReport())
generate_report(CSVReport())
```

Output:

``` text
Exporting PDF report...
Exporting Excel report...
Exporting CSV report...
```

`generate_report()` does not need to know the exact class of the object.
It only expects the object to provide an `export()` method.

This is an important Python programming pattern.

## 16. Inheritance vs polymorphism

  -----------------------------------------------------------------------
  Inheritance                         Polymorphism
  ----------------------------------- -----------------------------------
  One class inherits from another     Different objects respond to a
  class.                              common operation.

  Focuses on code reuse and class     Focuses on flexible behaviour.
  relationships.                      

  Uses parent and child classes.      Often uses a common method or
                                      interface.

  Example: `Student(User)`            Example: different
                                      `process_payment()`
                                      implementations.

  Supports method overriding.         Method overriding is one way to
                                      achieve polymorphism.
  -----------------------------------------------------------------------

### How they work together

In the payment example:

1.  `Payment` is the parent class.
2.  `UpiPayment`, `CardPayment`, and `NetBankingPayment` inherit from
    `Payment`.
3.  Each child class overrides `process_payment()`.
4.  The same method call produces different behaviour.

Inheritance provides the class relationship. Method overriding provides
different implementations. Polymorphism lets your code work with those
objects through a common operation.

------------------------------------------------------------------------

# Part 3: Programming Tasks

Complete the tasks in order. Start with the basic requirements, test
your program, and then add the extra requirements.

For every task:

-   Write the complete Python program.
-   Create the required objects.
-   Call the relevant methods.
-   Display meaningful output.
-   Test your program with at least two different objects where
    appropriate.
-   Do not copy the examples above as your solution. Apply the concepts
    to the new scenarios.

# A. Inheritance: 10 Programming Tasks

## Task 1: Employee Management System

Create a parent class named `Employee`.

Requirements:

-   Store `name`, `email`, and `employee_id` in the parent class.
-   Define a method `display_details()` to display these values.
-   Create a child class named `Developer`.
-   Add `programming_language` and `experience` as child-specific
    attributes.
-   Define a method `write_code()` that displays the developer's
    programming language.
-   Create two Developer objects and display their details.

**Practice focus:** Creating a parent class and inheriting its
attributes and methods.

## Task 2: Online Learning Platform

Create a parent class named `User`.

Requirements:

-   Store `name`, `email`, and `password`.
-   Define `login()` and `logout()` methods.
-   Create two child classes: `Student` and `Instructor`.
-   Add `roll_no` and `course` to `Student`.
-   Add `employee_id` and `subject` to `Instructor`.
-   Create one object of each child class.
-   Verify that both objects access the inherited login and logout
    methods.

**Practice focus:** Multiple child classes inheriting from one parent
class.

## Task 3: Vehicle Rental Application

Create a parent class named `Vehicle`.

Requirements:

-   Store `brand`, `model`, and `rental_price`.
-   Define a method `display_vehicle_details()`.
-   Create a child class named `Car`.
-   Add `number_of_seats` and `fuel_type`.
-   Define a method `book_car()` to display a booking confirmation.
-   Create a Car object and display all its details.

**Practice focus:** Reusing parent attributes and adding child-specific
attributes.

## Task 4: Hospital Management System

Create a parent class named `Person`.

Requirements:

-   Store `name`, `age`, and `phone_number`.
-   Define a method `display_person_details()`.
-   Create two child classes: `Doctor` and `Patient`.
-   Add `specialization` and `doctor_id` to `Doctor`.
-   Add `patient_id` and `disease` to `Patient`.
-   Create objects for a doctor and a patient.
-   Display their complete details.

**Practice focus:** Building a parent class for common information
shared by different roles.

## Task 5: E-commerce User Accounts

Create a parent class named `Account`.

Requirements:

-   Store `username`, `email`, and `account_status`.
-   Define `activate_account()` and `display_account()`.
-   Create a child class named `Seller`.
-   Add `shop_name` and `product_category`.
-   Define a method `add_product()` to display the product being added.
-   Create a Seller object and demonstrate all inherited and
    child-specific methods.

**Practice focus:** Extending a general account with role-specific
functionality.

## Task 6: Use `super()` in an Employee System

Create a parent class named `Employee`.

Requirements:

-   Initialize `name`, `employee_id`, and `salary` inside the parent
    constructor.
-   Create a child class named `Manager`.
-   Initialize `department` and `team_size` inside the child
    constructor.
-   Use `super().__init__()` to initialize the parent attributes.
-   Define `display_manager_details()` to display all five attributes.
-   Create two Manager objects with different values.

**Practice focus:** Calling the parent constructor using `super()`.

## Task 7: Library Management System

Create a parent class named `LibraryMember`.

Requirements:

-   Store `member_name`, `member_id`, and `membership_type`.
-   Define `display_member_details()`.
-   Create a child class named `StudentMember`.
-   Add `college_name` and `department`.
-   Define `borrow_book()` to display a borrowing confirmation.
-   Use `super()` to initialize the parent attributes.
-   Create and test a StudentMember object.

**Practice focus:** Using `super()` while adding child-specific
attributes and methods.

## Task 8: Food Delivery Application

Create a parent class named `DeliveryPartner`.

Requirements:

-   Store `partner_name`, `partner_id`, and `vehicle_number`.
-   Define a method `display_partner_details()`.
-   Create a child class named `BikeDeliveryPartner`.
-   Add `bike_model` and `delivery_zone`.
-   Use `super()` to initialize the parent attributes.
-   Define a method `accept_order()` that displays an order acceptance
    message.
-   Create two delivery partner objects.

**Practice focus:** Combining inherited and child-specific information
in a practical application.

## Task 9: Banking Application

Create a parent class named `BankAccount`.

Requirements:

-   Store `account_holder`, `account_number`, and `balance`.

-   Define `display_account_details()`.

-   Define `deposit(amount)` to increase the balance.

-   Create a child class named `SavingsAccount`.

-   Add `interest_rate`.

-   Use `super()` to initialize the parent attributes.

-   Define `calculate_interest()` to calculate simple annual interest
    using:

    `interest = balance * interest_rate / 100`

-   Create a SavingsAccount object, deposit money, and calculate
    interest.

**Practice focus:** Inheriting data and reusable business operations.

## Task 10: Design a Multi-level Inheritance System

Develop a simple organizational structure using three levels of
inheritance.

Requirements:

-   Create a parent class named `Person` with `name` and `age`.
-   Create a child class named `Employee(Person)` with `employee_id` and
    `salary`.
-   Create another child class named `Developer(Employee)` with
    `programming_language` and `project_name`.
-   Use `super()` at each inheritance level.
-   Define suitable methods to display information at each level.
-   Create a Developer object and access attributes from all three
    classes.

**Practice focus:** Understanding multi-level inheritance and
constructor chaining.

------------------------------------------------------------------------

# B. Polymorphism: 10 Programming Tasks

## Task 1: Notification System

Develop a notification system for a web application.

Requirements:

-   Create a parent class named `Notification`.
-   Define a method named `send(message)`.
-   Create child classes named `EmailNotification`, `SMSNotification`,
    and `PushNotification`.
-   Override `send()` in each child class.
-   Each implementation should display a different delivery message.
-   Store the objects in a list and call `send()` inside a loop.

**Practice focus:** Method overriding and polymorphism.

## Task 2: Payment Processing System

Develop a payment module for an e-commerce application.

Requirements:

-   Create a parent class named `Payment`.
-   Define a method `process_payment(amount)`.
-   Create `UpiPayment`, `CardPayment`, and `NetBankingPayment` child
    classes.
-   Override `process_payment()` in each class.
-   Create one object for each payment method.
-   Store the objects in a list.
-   Process an amount of your choice using a loop.

**Practice focus:** Using one method name for different payment
behaviours.

## Task 3: Report Exporting System

Develop a report exporting module.

Requirements:

-   Create a parent class named `Report`.
-   Define a method `export()`.
-   Create child classes named `PDFReport`, `ExcelReport`, and
    `CSVReport`.
-   Override `export()` in each child class.
-   Display a different export message for each format.
-   Call the same method on all three objects using a loop.

**Practice focus:** Applying polymorphism to a common software feature.

## Task 4: Authentication System

Develop an authentication module for an application.

Requirements:

-   Create a parent class named `Authentication`.
-   Define a method `authenticate(username, password)`.
-   Create child classes named `EmailAuthentication`,
    `OTPAuthentication`, and `BiometricAuthentication`.
-   Override `authenticate()` in each child class.
-   Display the authentication method being performed.
-   Create objects and call the same method with suitable sample inputs.

**Practice focus:** Different implementations of a common authentication
operation.

## Task 5: File Storage System

Develop a file storage module.

Requirements:

-   Create a parent class named `Storage`.
-   Define a method `upload_file(filename)`.
-   Create child classes named `LocalStorage`, `CloudStorage`, and
    `DatabaseStorage`.
-   Override `upload_file()` in each class.
-   Display where the file is being stored.
-   Use a list and loop to call the method on each object.

**Practice focus:** Designing interchangeable storage implementations.

## Task 6: Shipping Cost Calculator

Develop a shipping module for an e-commerce application.

Requirements:

-   Create a parent class named `Shipping`.
-   Define a method `calculate_cost(weight)`.
-   Create child classes named `StandardShipping`, `ExpressShipping`,
    and `SameDayShipping`.
-   Override `calculate_cost()` in each class.
-   Use a different rate per kilogram for each shipping method.
-   Calculate the shipping cost for a 5 kg package.
-   Display the shipping method and calculated cost.

**Practice focus:** Different business rules implemented through the
same method.

## Task 7: Media Player Application

Develop a media player module.

Requirements:

-   Create a parent class named `MediaPlayer`.
-   Define a method `play()`.
-   Create child classes named `AudioPlayer`, `VideoPlayer`, and
    `PodcastPlayer`.
-   Override `play()` in each child class.
-   Display a different playback message for each media type.
-   Store all objects in a list and call `play()` using a loop.

**Practice focus:** Implementing the same operation for different object
types.

## Task 8: Database Connection System

Develop a database connection module.

Requirements:

-   Create a parent class named `Database`.
-   Define methods `connect()` and `disconnect()`.
-   Create child classes named `MySQLDatabase`, `PostgreSQLDatabase`,
    and `MongoDBDatabase`.
-   Override both methods in every child class.
-   Display the appropriate database connection and disconnection
    messages.
-   Call both methods for each object using a loop.

**Practice focus:** Using a common interface for different database
systems.

## Task 9: Tax Calculation System

Develop a tax calculation module.

Requirements:

-   Create a parent class named `TaxCalculator`.
-   Define a method `calculate_tax(amount)`.
-   Create child classes named `GSTCalculator`, `IncomeTaxCalculator`,
    and `ServiceTaxCalculator`.
-   Override `calculate_tax()` in each child class.
-   Apply a different sample tax rate in each class.
-   Calculate tax for an amount of ₹10,000.
-   Display the tax type, rate, and calculated tax.

**Practice focus:** Implementing different calculation rules through one
common method.

## Task 10: E-commerce Order Processing System

Develop a simplified order processing module.

Requirements:

-   Create a parent class named `OrderProcessor`.
-   Define a method `process_order(order_id)`.
-   Create child classes named `OnlineOrder`, `StorePickupOrder`, and
    `SubscriptionOrder`.
-   Override `process_order()` in each child class.
-   Display the appropriate processing steps for each order type.
-   Create three objects and store them in a list.
-   Call `process_order()` for each object using a loop.
-   Add a fourth order type of your choice without changing the loop.

**Practice focus:** Combining method overriding, polymorphism, and
extensible application design.

------------------------------------------------------------------------

# Part 4: Final Revision

## Quick questions

Try answering these without looking at the explanations.

1.  What is inheritance?
2.  What is the difference between a parent class and a child class?
3.  What does `class Student(User)` mean?
4.  Why do you use `super()`?
5.  What happens if a child class defines its own constructor but does
    not call the parent constructor?
6.  Can a child class define its own methods?
7.  What is an IS-A relationship?
8.  What is polymorphism?
9.  What is method overriding?
10. How does Python choose which overridden method to execute?
11. Is inheritance required for every form of polymorphism in Python?
12. How do inheritance and polymorphism work together?

## Final concept summary

  -------------------------------------------------------------------------
  Concept                 What it means           Example
  ----------------------- ----------------------- -------------------------
  Inheritance             A child class receives  `Student(User)`
                          features from a parent  
                          class.                  

  Parent class            Defines common          `User`
                          attributes and methods. 

  Child class             Inherits and extends a  `Student`
                          parent class.           

  `super()`               Calls a method from the `super().__init__(...)`
                          parent according to the 
                          method resolution       
                          order.                  

  Method overriding       A child class provides  `process_payment()`
                          its own implementation  
                          of an inherited method. 

  Polymorphism            A common operation      Different payment objects
                          produces behaviour      process payments
                          appropriate to the      differently.
                          object.                 

  Duck typing             Objects are used based  Different report objects
                          on the methods they     implement `export()`.
                          provide.                
  -------------------------------------------------------------------------

## Recommended practice order

1.  Complete Inheritance Tasks 1--5.
2.  Practise `super()` with Inheritance Tasks 6--9.
3.  Complete multi-level inheritance in Task 10.
4.  Complete Polymorphism Tasks 1--5.
5.  Complete Polymorphism Tasks 6--10.
6.  Revisit the payment-processing example and add a new payment type
    without changing the processing loop.

You understand these concepts when you can create the classes, explain
why each class exists, trace the method calls, and add a new child class
without duplicating existing code.
