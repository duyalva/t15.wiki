Product Goal: An easy-to-use, mobile, trip planning application that satisfies a global audience.

Sprint Goal: Add tour request, optimizer factories, and calculator factories with some optimization to the existing product.

Sprint Leader: Leonardo Rodolico

## Definition of Done

Have a functional website that properly measures the distances between client-requested locations, with optimized protocols and functioning factories. Possibly having benchmarking to compare performance between different optimization methods.

## Policies

* Use proper GitHub etiquette and always be professional and courteous with each other.

* Don't break main, run it before publishing the branch to prevent an accidental merge.

* Write clean code.

* start using code inspections every sprint.

* Keep each other in the loop.

### Mobile First Design

* Design for mobile, tablet, laptop, and desktop in that order.

* Use ReactStrap for a consistent user experience (no HTML, CSS, style, etc.).

### Clean Code

Monitor code smells and duplication using Code Climate.

### Test Driven Development

Use Test-Driven Development to implement the proposed changes using Clean Code practices, writing automated unit tests for each code change using JUnit for Java and Jest for JavaScript.

### Processes

* Main is not broken 
* Always follow GitHub Etiquette 
* Implement changes with TDD
* Write unit tests
* verify API's
* Monitor code quality
* code inspections every sprint

## Metrics

Planned: 3 Epics (Shorter protocol, Shorter construction, 2Opt) 27 issues created 27 story points

Completed: 2 Epics (Shorter protocol, Shorter construction) 50 issues completed


## Planned Epics  
This should be completed in order:

**Epic 1:** Shorter protocol

The basic protocol that allows a request to be sent, and a response returned. No optimization of the places order is required.

**Epic 2:** Shorter construction

Implements the nearest neighbor algorithm to greedily construct shorter tours based on distances. This can take a while.

**Epic 3:** Shorter improvement2opt

This can reduce the length of the tours constructed. This can take a bit longer than construction.

**Epic 4:** Shorter improvement3opt

This can further reduce the length of the constructed tours. However, it can run for a very long time.

**Epic 5:** Shorter concurrency

This can improve the performance of any of these algorithms depending on the number of cores/processors available.

## UML

![image](https://github.com/user-attachments/assets/a4072998-5f91-4d6c-a438-6308ab3af153)


## AI Use
* Used in creating OneOptimizer tests
* Used in some test cases for Coin test
* Used in debugging MonteCarlo class
* Used in helping writing tests for MonteCarlo
* Used in helping debugging tests for MonteCarlo
* Used in ideas for TwoOptimizer tests
* Used in ideas for ThreeOptimizer Tests
* Used for legDistances method in TwoOptimizer

## Scrums

### Scrum Update - Sprint 3

| Weekday  | Date   | Tasks Completed                                      | Tasks in Progress                                   | Impediments |
|----------|--------|------------------------------------------------------|----------------------------------------------------|-------------|
| Wednesday | (03/05) | - Sprint planning (Whole team)|||

### 🚀 Scrum Advice & Action Items
- **Mention issue numbers** when discussing tasks to provide context  
- **Burndown chart check-in**: Monitor progress for the upcoming deadline  
- **Halfway point reached**: Ensure task completion is on track  
- **Review the roadmap** for upcoming priorities  
- **Plan blockers ahead** to minimize delays in future sprints  


### Scrum Update - Sprint 3

| Weekday  | Date   | Tasks Completed                                      | Tasks in Progress                                   | Impediments |
|----------|--------|------------------------------------------------------|----------------------------------------------------|-------------|
| Tuesday | (03/11) | - Sprint planning (Whole team)|- Sprint planning (Whole team)|-Making classes out of order (Michael)<br>-Moving apartments (Bryce)<br>-No clear goal on what our process should be (Whole team)|

### 🚀 Scrum Advice & Action Items
- Make sure to use the burndown chart to see if your team is getting close to achieving their goal.
- The goal for the burn-up chart is to maintain a steady, linear increase in the completed tasks line, ensuring it moves consistently upward throughout the project timeline.

## 🗓 Week 2 Update (Tuesday – 03/11/2025)

| Weekday | Date       | Tasks Completed                                 | Tasks in Progress             | Impediments                                                                 |
|---------|------------|-------------------------------------------------|-------------------------------|------------------------------------------------------------------------------|
| Tuesday | 03/11/2025 | - Sprint planning (Whole team)<br>- Met with TA Emily Cosgriff for Scrum check-in | - Sprint planning (Whole team) | - Michael: Making classes out of order<br>- Bryce: Moving apartments<br>- Whole team: No clear goal on what our process should be |

### ✅ Action Items
- Use the burndown chart to check goal completion progress.
- For the burn-up chart, maintain a steady, linear increase in completed tasks.

## Retrospective

**Things that went well**

We were very confident going into this sprint because we were learning from the mistakes we made from 1 and 2. We were writing our code much earlier and giving plenty of time to give each other feedback. We were also able to get full points on our sprint half and thought we could continue our fast workflow.

**Things that we need to improve**

We weren't prepared for the entire scope of the project, as we missed out on completing our second scrum and were constantly confused with certain parts. Spring break also slightly messed with our workflow as we were coming out of vacation and forgetting the work we had completed prior to it.

**Many thing we will change next time**

* We will use the guide wiki a lot more, as it actually clears up a lot of the questions we were mulling on for the whole sprint.
* We will actually update the wiki daily with the issues that are being worked on, dependencies, and such.
* We will have a clearer idea and sooner internal deadline.
