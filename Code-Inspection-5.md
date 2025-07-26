Subject: **MonteCarlo.java**

Meeting: **4/27/2025, 8:00 PM, MS Teams**,

The goal of an Inspection is to find defects.
We first identify the code we wish to inspect, determine the time we wish to meet and determine the checklist we will use to find faults in our code during the preparation before the meeting. 
This should be completed 2 days before the meeting to allow the team members to complete their preparation.

# Preparation

Note the minutes each person spent reviewing the code in preparation before the meeting.
During the preparation, students must note any problems in the table below.

| Developer | Minutes |
| :--- | ---: |
|Bryce |30 |
|Zack  |30 |
|Cougar|30|
|Leo |30|
|Michael|30|

# The List Of Files The Team Inspected Together
* CalculatorFactory.java
* OneOptimizer.java
* HaversineCalculator.java



# All Problems Found
List each potential defect found in the code during preparation, including duplicates found by other teammates.
The table should be sorted by file and line.
Discuss these issues in the meeting.
Add a GitHub issue for each defect that requires a modification to the system after the meeting.
| File | Line | Found by | Problem | Severity | GitHub # |
| :--- | ---: | :--- | :--- | :---: | ---: |
| CalculatorFactory.java | Multiple | Leo | Not a proper factory, is supposed to contain only static methods | 1 | 419|

# Data Fault Problems Found
| File | Line | Found by | Problem | Severity | GitHub # |
| :--- | ---: | :--- | :--- | :---: | ---: |
| HaversineCalculator.java| 10| Bryce| earth radius needs to be greater than 0| minor| #421|

# Control Faults Problems Found
| File | Line | Found by | Problem | Severity | GitHub # |
| :--- | ---: | :--- | :--- | :---: | ---: |
| OneOptimizer.java| 15| Cougar| There is a potential problem of this throwing a NullPointerException if it is null. However there is no check for this| Minor | #418|

# Parameter Fault Problems Found
| File | Line | Found by | Problem | Severity | GitHub # |
| :--- | ---: | :--- | :--- | :---: | ---: |
| | | | | | |

# Interface Fault Problems Found
| File | Line | Found by | Problem | Severity | GitHub # |
| :--- | ---: | :--- | :--- | :---: | ---: |
| | | | | | |

# Storage Fault Problems Found
| File | Line | Found by | Problem | Severity | GitHub # |
| :--- | ---: | :--- | :--- | :---: | ---: |
| OneOptimizer.java| 17| Cougar| Calling this creates a new CalculatorFactory. This might be inefficient.| Minor| #417|

# Exception Fault Problems Found
| File | Line | Found by | Problem | Severity | GitHub # |
| :--- | ---: | :--- | :--- | :---: | ---: |
|CalculatorFactory.java|19|Michael|Message could be added to BadRequestException for clarity|low|#420|