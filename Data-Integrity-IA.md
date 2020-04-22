MATH:
* Things like "Open to students in Engineering excluding Electrical and Computer Eng, Nanotechnology Eng, Software Eng and Systems Design Eng." are not recognized in our data.
* "MATH 103 or 4U Calculus and Vectors" is only 103, when most students have taken 4U Calc and Vectors
* "(MATH 116 or 117 or 127 with a grade of at least 70%)" should have _mingrade_ for each of these courses as 70, but our parsing chooses 50, 50, 70
* "Level at least 2A Computer Engineering or Electrical Engineering students only." _studentsonly = Computer Engineering, Electrical Engineering_, but instead it has _Level at least 2A Computer Engineering, Electrical Engineering_
* **Check prereqs for MATH 218, 237, it went over line limit**
* "Only open to Science students in honours plans." not represented in the data
* "Honours Mathematics or Mathematical Physics students." like text for students only not represented.
* **Check MATH 213 and 218 Antireqs for weird case**

CO:

