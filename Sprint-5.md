Product Goal: An easy-to-use, mobile, trip planning application that satisfies a global audience.

Sprint Goal: Our goal is to have the user see a list of places near a location they selected on the map via a text search (id, name, municipality, region, or country) with the optional use of filters for the type of place or country. They should then be able to choose from said list of places and add them to the trip. 

Sprint Leader: Bryce Shakin

## Definition of Done

* Functional API endpoints for `find`, `near`, `findType`, and `findWhere`.
* Search returns relevant results in under one second.
* Filter options validated against configuration-supported values.
* All new protocols and features unit-tested using TDD.
* Postman collections updated and passing.
* All JSON schema validations installed and verified.
* Fully documented test cases for all edge conditions.

## Policies

* Use proper GitHub etiquette and always be professional and courteous with each other.
* Don't break main, run it before publishing the branch to prevent an accidental merge.
* Write clean code.
* Start using code inspections every sprint.
* Keep each other in the loop.
* Use Postman along side Unit Testing to increase test coverage.

### Mobile First Design

* Design for mobile, tablet, laptop, and desktop in that order.
* Use ReactStrap for consistent component styling.

### Clean Code

* Use modular classes and follow SOLID principles.
* Avoid code duplication and comment any unclear logic.
* Commit often with descriptive messages.
* Monitor quality using Code Climate.
* Avoid having any code smells. 

### Test Driven Development

* Write failing unit tests before implementing logic.
* Use JUnit (Java) and Jest (JavaScript) for testing.
* Include boundary and edge case coverage.
* Keep Postman test collections updated for each new protocol.

### Processes

* Main is not broken.
* All changes implemented via TDD.
* JSON schemas installed for new requests.
* All features registered in `ConfigRequest` and `MicroServer`.
* All Postman tests pass before merging to main.
* All Postman tests should utilize the response type given by the teacher.

## Metrics

* Unit test coverage > 85% for new classes.
* All Postman tests passing.
* Zero critical issues flagged in Code Climate.
* No new code smells or technical debt

## Planned Epics

<ins>**Prioritized Epics:**<ins/>

**Epic 1:** About: Team

**Epic 2:** About: Members

**Epic 3:** Distances: Protocol

**Epic 4:** Shorter: Protocol

**Epic 5:** Shorter: Construction

**Epic 6:** Near: Protocol (cities)  

**Epic 7:** Find: Protocol (cities)

<ins>**If above epics are completed, then:**<ins/>

**Epic 8:** Airports
[Airport Instructions](https://github.com/CSU-CS-314-Spring-2025/guide/wiki/Airports-Datasources)

## UML

<img width="816" alt="Screenshot 2025-04-01 at 3 14 48 PM" src="https://github.com/user-attachments/assets/80f40e64-f654-4ebb-816d-d492c88a36ca" />


## AI Use
* Used in helping create Vincenty tests
* used in distance tests
* some AI use for postman tests.
* Helped find what was causing a NullPointerException inside of the TwoOptimizer class.

## Scrums
Wednesday (4/30) team did a scrum meeting with a TA and discussed adding coverage to distance protocol. Additionally the team discussed how we are on track to complete the Tour protocol and how we are increasing our test coverage to our current preexisting code to make it more robust.

### Scrum Update - Sprint 5

| Weekday  | Date   | Tasks Completed                                      | Tasks in Progress                                   | Impediments |
|----------|--------|------------------------------------------------------|----------------------------------------------------|-------------|
|Tuesday|(4/23)|-ThreeOptimizer: Fix method with many parameters<br>-VincentyCalculator: Improve coverage<br>-Credentials: Add test cases<br>-HaversineCalculator: Check for negative Earth radius|-DriverManager: Create class<br>-Adding Postman tests for distances<br>-Creating a Java interface with SQL<br>-Creating test cases for Near|None|
|Friday|(5/2)|-Creating postman tests (finally) for Near|-Creating postman tests for Tour and Distances<br>-Attempting Find request  |None|
|Sunday|(5/4)|-Did a walkthrough of how to create Postman tests|-Adding Postman tests for all request classes<br>-Implement bounding box logic by latitude/longitude|None|
|Tuesday|(5/6)|-Implemented buildResponse for FindRequest<br>-More Postman tests created for request classes<br>-Fix how DistancesRequest handles formulas<br>-Fixed default calculator<br>-Fix calculator code smells|-Unit tests for edge lon/lan inputs<br>-Adding Postman for formulas|None|
|Wednesday|(5/7)|-Completed benchmarking for Distances<br>-Fixed TwoOptimizer never being called|None|



## Retrospective