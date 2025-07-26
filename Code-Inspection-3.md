Subject: **VincentyCalculator.java**

Meeting: **3/5/2025, 7:30 PM, MS Teams**,
         **3/9/2025, 8:30 PM, MS Teams**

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
* VincentyCalculator


# All Problems Found
List each potential defect found in the code during preparation, including duplicates found by other teammates.
The table should be sorted by file and line.
Discuss these issues in the meeting.
Add a GitHub issue for each defect that requires a modification to the system after the meeting.
| File | Line | Found by | Problem | Severity | GitHub # |
| :--- | ---: | :--- | :--- | :---: | ---: |
|VincentyCalculator |8 |Bryce |didnt check for NULL (Control faults) |1 |#179 |
|VincentyCalculator |12 |Leo |does not check to see if points are the same and return 0 |1 |#179 |
|VincentyCalculator |12 |Zach|does not check to see if it's at a pole |1 |#179 |
|VincentyCalculator |28 |Cougar| There is no explicit unit handling for earthRadius. |1| #179 |
|ConfigRequest |31|Leo|did not properly initialize a formulae arraylist with list of implemented formulae |1 |#203 |
|DistancesRequest |22 |Michael |bad request exception not being thrown |2 |#204 |



# Data Fault Problems Found
| File | Line | Found by | Problem | Severity | GitHub # |
| :--- | ---: | :--- | :--- | :---: | ---: |
| | | | | | |

# Control Faults Problems Found
| File | Line | Found by | Problem | Severity | GitHub # |
| :--- | ---: | :--- | :--- | :---: | ---: |
|VincentyCalculator |8 |Bryce |didnt check for NULL (Control faults) |1 |#179 |
|VincentyCalculator |12 |Leo |does not check to see if points are the same and return 0 |1 |#179 |
|VincentyCalculator |12 |Zach|does not check to see if it's at a pole |1 |#179 |
|MonteCarlo |16 |Cougar| Some flips might get lost in this line in the flips % cores !=0 |1| #246|

# Parameter Fault Problems Found
| File | Line | Found by | Problem | Severity | GitHub # |
| :--- | ---: | :--- | :--- | :---: | ---: |
|VincentyCalculator |28 |Cougar| There is no explicit unit handling for earthRadius. |1| #179|
|MonteCarlo |45 |Cougar| There is nothing ensuring that each thread performs at least one flip |1| #246|

# Interface Fault Problems Found
| File | Line | Found by | Problem | Severity | GitHub # |
| :--- | ---: | :--- | :--- | :---: | ---: |
|ConfigRequest |31|Leo|did not properly initialize a formulae arraylist with list of implemented formulae |1 |#203 |

# Storage Fault Problems Found
| File | Line | Found by | Problem | Severity | GitHub # |
| :--- | ---: | :--- | :--- | :---: | ---: |
| | | | | | |

# Exception Fault Problems Found
| File | Line | Found by | Problem | Severity | GitHub # |
| :--- | ---: | :--- | :--- | :---: | ---: |
|DistancesRequest |22 |Michael |bad request exception not being thrown |2 |#204 |