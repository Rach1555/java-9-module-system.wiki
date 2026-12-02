
Introduction

The [Java 9 Module System](https://www.tpointtech.com/java-9-module-system) is one of the most important features introduced in Java 9. It was developed to make Java applications more organized, secure, maintainable, and scalable.


Before Java 9, Java applications were mainly organized using packages and JAR files. However, managing dependencies between large applications and controlling access to internal packages could become difficult.


To solve these problems, Java 9 introduced the Java Platform Module System (JPMS), also known as Project Jigsaw.


The module system allows developers to divide applications into independent modules. Each module can define its dependencies and specify which packages are accessible to other modules.


In this article, we will learn about the Java 9 Module System, its features, components, advantages, and practical examples.

1. What Is the Java 9 Module System?

The Java 9 Module System is a feature that allows developers to organize Java applications into separate modules.

A module is a group of related packages, resources, and configuration information. It explicitly declares which other modules it depends on and which packages it makes available to other modules.

The module system improves encapsulation and dependency management in Java applications.

For example, a large application can be divided into different modules, such as:
- User Management Module
- Payment Module
- Database Module
- Authentication Module
- Reporting Module
Each module can work independently while communicating with other modules through defined interfaces.

2. Why Was the Module System Introduced in Java 9?

Before Java 9, Java applications used packages and JAR files to organize code. However, this approach had some limitations.

Some important reasons for introducing the module system are:
1. Better Encapsulation: It provides stronger control over which packages are accessible to other modules.
2. Dependency Management: Modules explicitly declare their dependencies.
3. Improved Security: Internal packages remain hidden unless they are explicitly exposed.
4. Scalability: Large applications can be divided into smaller and manageable modules.
5. Reliable Configuration: The module system checks dependencies and helps identify missing modules.
6. Smaller Runtime Images: Developers can create custom runtime images containing only the required modules.

3. Important Components of the Java 9 Module System

The Java 9 Module System contains several important components.

1. Module

A module is a logical unit of code that contains related packages and resources.

It has a unique name and defines its dependencies and accessible packages.

For example:
module com.example.application {
}


Here, com.example.application is the name of the module.

2. Module Descriptor

A module descriptor is a file named module-info.java.

It contains information about the module, including its name, dependencies, exported packages, and services.

Example:
module com.example.application {
    requires java.sql;
    exports com.example.application;
}


In this example:
- module declares the module name.
- requires specifies a dependency on another module.
- exports makes a package accessible to other modules.

3. Module Path

The module path is the location where the Java module system searches for modules.

It is similar to the classpath but is specifically designed to locate modules.

4. Module Graph

The module graph represents the dependency relationships between different modules.

It helps the Java module system determine which modules are required to execute an application.

4. Important Directives in Java 9 Module System

The module-info.java file contains different directives that define how a module interacts with other modules.

The important directives are explained below.

1. Requires Directive

The requires directive specifies that the current module depends on another module.

Syntax:
requires module_name;


Example:
module com.example.application {
    requires java.sql;
}


Here, the application module depends on the java.sql module.

2. Exports Directive

The exports directive makes a package accessible to other modules.

Syntax:
exports package_name;


Example:
module com.example.application {
    exports com.example.application;
}


This declaration allows other modules to access the public types in the specified package.

3. Opens Directive

The opens directive allows other modules to access the types and members of a package through reflection at runtime.

Syntax:
opens package_name;


Example:
module com.example.application {
    opens com.example.application.model;
}


It is useful for frameworks and libraries that require reflective access to application classes.

4. Uses Directive

The uses directive specifies that a module consumes a service.

Syntax:
uses service_interface;


Example:
module com.example.application {
    uses com.example.application.PaymentService;
}


Here, the module declares that it uses the PaymentService interface.

5. Provides Directive

The provides directive specifies an implementation of a service that a module provides.

Syntax:
provides service_interface with implementation_class;


Example:
module com.example.payment {
    provides com.example.application.PaymentService
        with com.example.payment.UPIPaymentService;
}


This declares that the module provides an implementation of the PaymentService interface.

These service directives are commonly used with the Java ServiceLoader mechanism. 


5. Example of Java 9 Module System

Let's understand the Java 9 Module System with a simple example.

Suppose we have a module named com.example.greeting that contains a class for displaying a greeting message.

Step 1: Create the module descriptor

Create a file named module-info.java.
module com.example.greeting {
    exports com.example.greeting;
}


Step 2: Create a Java class

Create a file named Greeting.java.
package com.example.greeting;

public class Greeting {

    public static void sayHello() {
        System.out.println("Hello, Welcome to Java 9 Module System!");
    }
}


Step 3: Create the main application class
package com.example.greeting;

public class Main {

    public static void main(String[] args) {
        Greeting.sayHello();
    }
}


Output:
Hello, Welcome to Java 9 Module System!


In this example, the module descriptor defines the module and exports its package. The Java classes provide the application functionality.

6. Features of Java 9 Module System

The Java 9 Module System provides several important features.
1. Modular Programming: It allows developers to divide large applications into smaller modules.
2. Strong Encapsulation: It controls access to packages and hides internal implementation details.
3. Explicit Dependencies: Each module declares the modules it requires.
4. Improved Security: It reduces unwanted access to internal application packages.
5. Better Maintainability: Developers can manage and update individual modules more easily.
6. Custom Runtime Images: It supports creating smaller Java runtime environments using required modules.
7. Service Management: It provides a standard mechanism for defining service providers and consumers.

7. Advantages of Java 9 Module System

Some important advantages of the Java 9 Module System are:
- Better Code Organization: Applications can be divided into logical modules.
- Improved Security: Internal packages are not automatically accessible to other modules.
- Easy Dependency Management: Dependencies are explicitly declared.
- Reduced Application Size: Unnecessary modules can be excluded from custom runtime images.
- Better Maintainability: Individual modules can be developed and maintained separately.
- Reliable Configuration: Missing dependencies and certain module conflicts can be detected during compilation or startup.

8. Limitations of Java 9 Module System

Despite its advantages, the Java 9 Module System has some limitations.
- It introduces additional configuration requirements.
- Migrating large existing applications can be challenging.
- Developers need to understand module descriptors and module paths.
- Some older libraries may require changes to work properly with strong encapsulation.
- Incorrect module dependencies can cause compilation or runtime errors.

9. Applications of the Java 9 Module System

The Java 9 Module System is useful in different types of Java applications.
- Enterprise Applications: Helps organize large applications into separate modules.
- Desktop Applications: Allows applications to include only the required Java components.
- Web Applications: Supports modular application architecture.
- Library Development: Helps developers define clear dependencies and public APIs.
- Microservices: Modular design concepts can help organize individual application components.
- Custom Runtime Development: Allows developers to create customized Java runtime images.

Conclusion

The Java 9 Module System is an important improvement in Java programming. It introduces modular programming through the Java Platform Module System (JPMS), allowing developers to organize applications into independent and manageable modules.


The module-info.java file plays an important role in defining module dependencies, package accessibility, and service relationships. Directives such as requires, exports, opens, uses, and provides help developers manage communication between modules.

Overall, the Java 9 Module System improves code organization, encapsulation, dependency management, and application maintainability