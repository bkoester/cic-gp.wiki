## CIC Code and Tables
We maintain a student-course and student-record table which are used in all analyses. It is best to place all the code in the same directory, and paths to the data can be specified in `config.R`. Below we describe the code organization, followed by the format of the tables. 

`grade_penalty.R`: This is the main function. The header includes examples, options, and a record of updates that we required. The first few executable lines of this call `config.R` and `startup.R`. Depending on which options are set, this will dump plots to PDF. In principle, with all of your paths set correctly, you should be able to compile and run this to get results.

`config.R`: This sets up the paths to data and code, some other local variables, and also specifies the list of courses to be analyzed. This needs to be set up locally by the user. Defaults are my own configuration at UMich.

`startup.R`: This downloads and compiles necessary R packages that we use. We have run into problems in the past with versioning (different flavors of R) of these libraries. Alternatively, you can install them yourself if you are familiar with R.

###Student Record Table

This includes one-time information about a student, and should be tab-delimited.  
**ID**: ID of the student, used to merge with columns of the student course table.     
**TEST_MATH**: ACT MATH SCORE (should also work with SAT scores).   
**TEST_ENGL**: ACT ENGL SCORE (ditto).   
**TEST_COMP**: ACT COMPOSITE SCORE (ditto).   
**GENDER**   : Reported student (M/F).  

###Student Course Table
Courses taken by a student and grade received are recorded here. There may be multiple lines per student, and this should also be tab-delimited.

**ID**: ID of the student, used to merge with columns of the student record table.  
**TERM**: Term the course was taken.  
**SUBJECT**: Subject area of course.  
**CATALOGNBR**: Catalog number of the course.  
**GRADE**: NBumerical field ranging from 0-4, indicating the grade received.   
**GPAO**: Grade point average in other classes up to, and including the term this course was taken. 
**SECTION**: The section of course that a student took.  