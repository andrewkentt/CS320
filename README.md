# CS 320 Software Testing Portfolio

This repository contains selected work from my CS 320 Software Testing course. The main focus of this project was creating and testing back-end service classes using Java and JUnit. The files included in this repository show my work with unit testing, requirement-based testing, and using tests to check that software behaves correctly with both valid and invalid input.

## What's included?

For Project One, I included the contact service files:

* `Contact.java`
* `ContactService.java`
* `ContactTest.java`
* `ContactServiceTest.java`

These files show how I created a simple service class and used JUnit tests to check the requirements. The contact object had rules for the contact ID, first name, last name, phone number, and address. The service class allowed contacts to be added, deleted, updated, and retrieved while making sure contact IDs stayed unique.

For Project Two, I included my summary and reflections report. This report explains my testing approach, how my tests were based on the software requirements, and how I used coverage results to support the quality of my tests.

## Reflection

### How can I ensure that my code, program, or software is functional and secure?

I can ensure that my code is functional by testing it against the requirements instead of only checking whether it runs. In this project, I used JUnit tests to check both normal cases and invalid cases. For example, I tested that valid contacts could be created, but I also tested that invalid phone numbers, null values, and fields that were too long would be rejected. This helped me make sure the program followed the rules it was supposed to follow.

To help keep software secure, I need to be careful about what input the program accepts. Even though this project was small and did not include login features or a database, input validation was still important. If a program accepts bad data, that can lead to bigger problems later. Testing invalid input helped me think more carefully about how the program should respond when something is wrong.

### How do I interpret user needs and incorporate them into a program?

I interpret user needs by turning the requirements into specific features and rules in the code. For this project, the requirements explained what each class needed to do, like limiting the length of fields, making sure IDs were unique, and preventing certain fields from being changed. I used those requirements as a guide for both the code and the tests.

This helped me see that user needs are not always written as code instructions. Sometimes they are written as rules or expectations, and it is the developer’s job to translate those into working software. The tests helped confirm that I interpreted the requirements correctly because each test checked a specific behavior the program needed to have.

### How do I approach designing software?

My approach to designing software is to start with the requirements and break the problem into smaller parts. In this project, each feature had an object class and a service class. The object class stored and validated the data, while the service class managed adding, deleting, updating, and retrieving objects. Separating the code this way made it easier to understand and easier to test.

I also try to keep the design simple when the project is small. For the service classes, I used a HashMap to store objects by their ID because each object needed a unique ID. This made the code easier to work with and avoided unnecessary complexity. This project helped me see that good software design is not just about writing code that works once. It is about writing code that is organized, testable, and easier to maintain later.
