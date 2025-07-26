Product Goal: An easy-to-use, mobile, trip planning application that satisfies a global audience.

Sprint Goal: Our goal is to have the user see a list of places near a location they selected on the map via a text search (id, name, municipality, region, or country) with the optional use of filters for the type of place or country. They should then be able to choose from said list of places and add them to the trip. 

Sprint Leader: Michael Alva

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

## Metrics

* Unit test coverage > 85% for new classes.
* All Postman tests passing.
* Zero critical issues flagged in Code Climate.
* No new code smells or technical debt

## Planned Epics

In order from top down we dont need to work on 2-opt or 3-opt this sprint, teacher said that we will have time for that on sprint 5.

**Epic 1:** Distance Protocol  
* Complete any remaining enhancements.  
* Ensure compatibility with newer location schema.

**Epic 2:** Tour Protocol  
* Connect search-based selections to tour creation.  
* Ensure round trip and segment ordering is maintained.

**Epic 3:** Tour Construction  
* Construct a tour from selected places.  
* Return optimized or raw tour based on user selection.

**New Protocols Below.**

**Epic 4:** Near Protocol (cities)  
* Return places near a lat/lon input.  
* Use bounding box filtering with distance-based scaling.  
* Filter and sort by proximity.

**Epic 5:** Find Protocol  
* Implement full-text search over id, name, municipality, region, or country.  
* Handle match + limit parameters.  
* Return selectable list to user.

**Epic 6:** Find Type  
* Extend find to include `type` filtering.  
* Use values from `config` response.

**Epic 7:** Find Where  
* Extend find to include `country` filtering.  
* Use values from `config` response.


## UML

<img width="816" alt="Screenshot 2025-04-01 at 3 14 48 PM" src="https://github.com/user-attachments/assets/80f40e64-f654-4ebb-816d-d492c88a36ca" />


## AI Use
* Used in formatting information on this wiki page.
* Some use in 2-opt
* Used for threeOptReversals method in ThreeOptimizer
* Helped make tests in TestThreeOptimizer
* Helped to make tests in oneOptimizer
* Used in helping writing tests for twoOptimizier
* Used in creating tests for database.

## Scrums

### Scrum Update - Sprint 4

| Weekday  | Date   | Tasks Completed                                      | Tasks in Progress                                   | Impediments |
|----------|--------|------------------------------------------------------|----------------------------------------------------|-------------|
|Thursday|(4/3)|-FindRequest: Create class and test<br>-All: Remove unused imports<br>-Geographical: Create class and test<br>-TwoOptimizer and ThreeOptimizer: Remove these duplicate test classes|None|None|
|Tuesday|(4/8)||Building ResultSet and adding Postman Tests to our Project
|Thursday|(4/10)|-All Optimizers: Remove Denver from constructs<br>-ThreeOptimizer: Implement reversal<br>-FindRequest: Create class and implement as by UML|-Database: Create class<br>-Connection: Create class|None|
|Tuesday|(4/15)|-MicroServer: Added function find API request<br>-Credentials: Create and implement class|-SQLGuide: Add class and subclasses<br>-Database: Create and implement class|None|

### 🚀 Scrum Advice & Action Items

## Retrospective