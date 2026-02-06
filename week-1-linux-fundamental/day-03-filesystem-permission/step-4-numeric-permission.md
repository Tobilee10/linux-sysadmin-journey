# TITLE: Set Numeric File Permission

Numeric permissions are written in three digit


|Permission| Symbol  | Value   |
|--------- |-------  | ------- |
| Read     |  r      |   4     |
| Write    |  w      |   2     |
| Execute  |  x      |   1     |


### How Numeric Values are Calculated
Each digit are calculated by adding permission values:

|Symbol | Calculation | Value |
|-------|-------------|-------|
| rwx   |    4+2+1    |    7  |
| rw-   |    4+2+0    |    6  |
| r-x   |    4+0+1    |    5  |
| r--   |    4+0+0    |    4  |
| ---   |    0+0+0    |    0  |


**syntax:** `chmod` **[owner] [group] [others]** `filename`

> `chmod` **755** s`cript.sh`


- [x] The `7` adds read write, and execute permissios to the user,  and others for script.sh.
- [x] The first `5` adds read and executes for the group.
- [x] And the last `5` adds read and executes for the others.

![numeric](images/numeric)
