## BTEC Progress report
This report only makes sense if you are using the BTEC Advanced grading plugin for Moodle, which can be found at 
https://moodle.org/plugins/view.php?plugin=gradingform_btec

This is a screen shot of the report early in its development
![BTEC progress report screen shot](https://raw.githubusercontent.com/marcusgreen/moodle-report_btecprogress/master/design/btec_progress.png)

This Moodle report shows a list of students along the left hand side and the BTEC graded assignments for columns. Only BTEC graded assignments will be shown, other assignments will be filtered out. The student names visible can be filtered by group. When starting the report all students are visible by default. A drop down is populated with the names of groups. Selecting a group will filter so only the names of the students in the group are shown.

Across the top of the report are the names of assignments followed by the criteria (e.g. P1,P2, M1, D1 etc). Under the name of the assignment it will show if the student has attempted it and what the current grade is. The key to the status is != New Submission,N=Not Submitted, A=Achieved,R=Referred. The background color of the cells will be colour coded to re-inforce the grade achieved.

The summary column on the far right after the final assignment shows the overall grade achieved on the course so far. The summary column will be subtractive. So if you have a distinction on Assignment 1 but have yet to submit work for other assignments you are assumed to currently be on for a distinction.

The report will not be visible to students, only tutors (the purpose is to give them an overview of progress)


Things that won't be available in release 1:
No exporting to other formats (e.g. no support for Excel, or CSV formats)