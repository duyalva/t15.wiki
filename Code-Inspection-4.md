Subject: **MonteCarlo.java**

Meeting: **4/4/2025, 11:30 AM, MS Teams**,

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
* MonteCarlo.java


# All Problems Found
List each potential defect found in the code during preparation, including duplicates found by other teammates.
The table should be sorted by file and line.
Discuss these issues in the meeting.
Add a GitHub issue for each defect that requires a modification to the system after the meeting.
| File | Line | Found by | Problem | Severity | GitHub # |
| :--- | ---: | :--- | :--- | :---: | ---: |
|MonteCarlo.java | 16| Cougar| The flips are not evenly divisible by the cores so some of the flips might go missing.| low | #316|
|MonteCarlo.java| 21 | Zachary Kinnaman | result.get() can block indefinitely – no fail-safe | low | #316 |
|MonteCarlo.java| 24 | Zachary Kinnaman | ExecutorService.shutdown doesn't check if any threads are still running before executing | medium | #318 |
|MonteCarlo|23|Bryce |exception fault |low |#317|
|MonteCarlo|27|Michael| The exception should not printing and should instead log |low|#317|

# Data Fault Problems Found
| File | Line | Found by | Problem | Severity | GitHub # |
| :--- | ---: | :--- | :--- | :---: | ---: |
|MonteCarlo.java | 16| Cougar| The flips are not evenly divisible by the cores so some of the flips might go missing.| low | #316|
| | | | | | |

# Control Faults Problems Found
| File | Line | Found by | Problem | Severity | GitHub # |
| :--- | ---: | :--- | :--- | :---: | ---: |
|MonteCarlo.java| 21 | Zachary Kinnaman | result.get() can block indefinitely – no fail-safe | low | #316 |
|MonteCarlo.java| 24 | Zachary Kinnaman | ExecutorService.shutdown doesn't check if any threads are still running before executing | medium | #318 |

# Parameter Fault Problems Found
| File | Line | Found by | Problem | Severity | GitHub # |
| :--- | ---: | :--- | :--- | :---: | ---: |

# Interface Fault Problems Found
| File | Line | Found by | Problem | Severity | GitHub # |
| :--- | ---: | :--- | :--- | :---: | ---: |

# Storage Fault Problems Found
| File | Line | Found by | Problem | Severity | GitHub # |
| :--- | ---: | :--- | :--- | :---: | ---: |
| | | | | | |

# Exception Fault Problems Found
| File | Line | Found by | Problem | Severity | GitHub # |
| :--- | ---: | :--- | :--- | :---: | ---: |
|MonteCarlo|26|Bryce |exception fault |low |#317|
|MonteCarlo|27|Michael| The exception should not printing and should instead log |low|#317|