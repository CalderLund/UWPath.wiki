MATH:
* Things like "Open to students in Engineering excluding Electrical and Computer Eng, Nanotechnology Eng, Software Eng and Systems Design Eng." are not recognized in our data.
* "MATH 103 or 4U Calculus and Vectors" is only 103, when most students have taken 4U Calc and Vectors
* "(MATH 116 or 117 or 127 with a grade of at least 70%)" should have _mingrade_ for each of these courses as 70, but our parsing chooses 50, 50, 70
* "Level at least 2A Computer Engineering or Electrical Engineering students only." _studentsonly = Computer Engineering, Electrical Engineering_, but instead it has _Level at least 2A Computer Engineering, Electrical Engineering_
* Check prereqs for MATH 218, 237
* "Only open to Science students in honours plans." not represented in the data
* "Honours Mathematics or Mathematical Physics students." like text for students only not represented.
* Check MATH 213 and 218 Antireqs

CO:
* (MATH 106, MATH 114, MATH 115 with a grade of at least 70%) should have all 70 requirement
* (AMATH/PMATH 331 or PMATH 351) should be "AMATH 331 or PMATH 331 or PMATH 351" rather than "PMATH 331 or PMATH 351"
* **(CO 367 and one of CO 250, 352) or CO 255 should not be CO 367, CO 250 or CS 352 or CS 255**
* CO 370 taken prior to winter 2004 translates to CO 370, CO 200

PMATH:
* Check PMATH 320, 321, 370
* (AMATH/PMATH 331 or MATH 247 or PMATH 333) becomes PMATH 331 again
* PMATH 351 with a grade of at least of 60% has grade of 50
* PMATH 399 taken Winter 2019 translates to PMATH 399, PMATH 201

STAT:
* **(One of MATH 128, 138, ...) & (One of STAT 220, ...) translates to MATH 128 or MATH 138 or ... or STAT 220 or ...**
* ((One of MATH 116, 117, 137, 147) with a minimum grade of 80%) gives all grades of 50
* Check STAT 230, 231, 316, 340
* MATH 138/148 & STAT 230/240 chooses " or " instead of ", "
* **STAT 341 or (STAT 330 and 340) translates to STAT 341 or STAT 330, STAT 340**

CS:
* Check CS 335, 370, 371
* **"Antireq: BME 292/393, CS 241, 251, SYDE 192" becomes "BME 292, CS 241, ...", while ": SYDE 348/548" becomes "SYDE 348, SYDE 548"**

GENE:
* "Level at least 1B Chemical, Civil, Environmental, Geological, Management or Mechanical Engineering" only grabs level but not students only
* "Level at least 1A Computer or Electrical Engineering or 2A Management Engineering" does not handle multiple year requirements

CHEM:
* **"Prereq: CHEM 120L." becomes "CHEM 120"**
* "Level 2A Honours Biochemistry, Chemistry or Medicinal Chemistry students only" outputs 1A
* **"CHEM 120, 123 or CHEM 121, 125" needs to be "CHEM 120, CHEM 123" or "CHEM 121, CHEM 125"**
* **"Prereq: CHEM 123 or CHEM 125" translates to "CHEM 123"**
* "Not open to students in the Faculty of Mathematics" should have Mathematics as not open
* "Honours Biochemistry, Chemistry or Medicinal Chemistry" should be recognized for students only
* **"CHEM 254, one of CHEM 240, MATH 227, MATH 228" becomes "CHEM 254 or CHEM 240 or MATH 227 or MATH 228"**
* **"CHEM 392A" becomes "CHEM 392"**
* **"CHEM 262, 266, NE 122/222" antireq becomes "CHEM 262, CHEM 266, NE 122" while "CHEM 264, 266, NE 122/222" becomes "CHEM 264, CHEM 266, NE 122, NE 222" as desired**
* **"CHEM 494A/B" antireq becomes "CHEM 494A"**

MGMT:
* All good

MSCI:
* "Level at least 1A Management Engineering" has Management Engineering not been recognized
* "Not open to students in the Faculty of Mathematics except for Software Engineering." not doing anything
* Check MSCI 334, 431, 432, 446, 452, 454, 541, 551, 555, 
* MSCI 442 is dumb
* What is this, "Prereq: MSCI 332, 333, 431; 334 or 432"?
* "Not open to Software Engineering students or Engineering students in the Software Engineering option. Not open to Management Engineering students." becomes "Management Engineering"

PHYS:
* "PHYS 111 (minimum grade 70%) or PHYS 115 or 121 or ECE 105." gives all 50
* **"PHYS 132L" prereq becomes "PHYS 132"**
* Check PHYS 233, 239, 334, 383
* **"Prereq: ..., (MATH 227 or co-requisite: AMATH 231).", PHYS 242, similar for PHYS 359**
* **"Prereq: PHYS 112 or 122 and two of PHYS 234, 242, 256, 275, 358, AMATH 271" how?**
* "One of PHYS 122 (winter 2019 or later), 224, 242" becomes "PHYS 122 or PHYS 201, PHYS 224, PHYS 242"
* **"One of ...; One of MATH 128, ...,(SYDE 111,112);One of ...;" Needs to be treated as "MATH 128 or ... or (SYDE 111, SYDE 112)"**
* **"(PHYS 334 or AMATH 373); PHYS 363; (PHYS 364 and 365) or (AMATH 332, 351, 353)" similar as above**

SYDE:
* **"Prereq: 1B Systems Design Engineering. Anitreq: BME 292L" is dumb case, we choose BME 292 as a prereq here**
* "Level at least 3A Biomedical Engineering or Level at least 3B Systems Design Engineering" chooses 3A for all
* "BME 213 or SYDE 212 (with minimum grade of 70%)" has 50 on both
* **"3A Systems Design Engineering or (MATH 115 and MTE 202 and level at least 3A Mechatronics Engineering)" is dumb**
* Check SYDE 542

ECE:
* "Level at least 1A Computer Engineering or Electrical Engineering." not recognizing Comp Eng and Elec Eng
* "Computer and Electrical Engineering students" Not doing anything
* "Prereq: 2A Electrical Engineering or Computer Engineering" not seeing 2A or ECE and CE
* **"(ECE 140, 240; Level at least 2B Computer Engineering or Electrical Engineering) or (ECE 140, MATH 213; Level at least 3A Software Engineering)" need to handle this**
* **"Prereq: (ECE 105, 106) or (PHYS 112 or 122); (ECE 205 or MATH 211) or ((MATH 227 or 237 or 247) and (MATH 228 or AMATH 250 or 251))." is not parsed properly at all**
* **"Prereq: (One of PHYS 112, 122) or (ECE 105, 106); (One of MATH 108, 119, 128, 138, 148)." also bad**
* **"Prereq: ECE 498A" seen as ECE 498**
* **"Antireq: ... ECE/MTE 309 ..." seen as just MTE 309**

HLTH:
* **"PSYCH 101/101R" becomes PSYCH 101 or PSYCH 101**
* **"ISS/SDS 251R" seens as SDS 251**
* "Level at least 2B Applied Health Sciences students or Honours Social Development Studies Social Policy Specialization students" only seeing 2B
* **"HLTH 202 and Level at least 3A or 3A Nutrition Minor" needs to be dealt with like ECE cases**

EMLS:
* All good

HRM:
* **"Three of HRM 301, 303, 305, 307" becomes HRM 301, HRM 303, HRM 305, HRM 307**

SE:
* "Prereq: Software Engineering" has nothing
* "CS 240, (CS 246 or 247);PD 10;" not picking up PD 10

AFM:
* "Prereq: First-year Accounting and Financial Management, Mathematics/Chartered Professional Accountancy, or Biotechnology/Chartered Accountancy students" translates to nothing
* **"Prereq: AFM 101 or BUS 127W/227W." not W**
* "Arts & Business, Environment & Business, Sci & Business, Hon Rec & Leisure Studies, Hon Rec & Business, Hon Biotechnology/Economics, Human Resources Management, or Management Studies stdnts." Seen as _Arts and Business_
* "Prereq: AFM 100; second-year Accounting..." not seeing 2A as requirement
* "Prereq: AFM 121; Level 2A or 3A; " why?
* **"Prereq: (AFM 101, 102) or AFM 123; AFM 231/LS 283;" becomes AFM 101, AFM 102 or AFM 123, AFM 231 or LS 283**
* Check antireq AFM 231
* **"AFM 415 (LEC 001) taken fall 2017, fall 2018" becomes AFM 415, AFM 201, AFM 201 as antireq**
* **"Antireq: AFM 431, PHIL 215/ARBUS202" becomes AFM 431, PHIL 215, PHIL 202**
* "AFM 417 taken S14, S15, S16, W16" becomes AFM 415, AFM 201, AFM 201, AFM 201

AMATH:
* Check AMATH 242, 342
* **"Prereq: MATH 136 or 146, 237 or 247, STAT 230or240 &(one of AFM 272/ACTSC 291,ACTSC 371,ECON 371,BUS 393W);" becomes MATH 136 or MATH 146 or MATH 237 or MATH 247 or ...**
* **"...(one of AMATH 250 or 251, MATH 211/ECE 205,...)" has _AMATH 250 or AMATH 251 or MATH 211 or ..._**
* "Third year standing in an Honours plan" not recognized
* **"(AMATH/PMATH 332 or PMATH 352) and AMATH 351" becomes PMATH 332 or PMATH 352, AMATH 351**

COMM:
* "BUS 387W" becomes BUS 387

MTHEL:
* **"EMLS/ENGL 129R" seen as ENGL 129**
* "At least 70% in one of EMLS 101R, 102R,..." only 70 for first course
* "Actuarial Science or Statistics major students" not recognized
* **"Cross-listed with ENGL 378" should imply antireq**

ENGL:
* Nothing appears in Data

MTE:
* "1A Mechatronics Engineering" only taking 1A
* "2A Mechatronics Engineering" not choosing any term should be only 2A
* "Cross-listed with ECE 309" should create an antireq
* "[Note: Not open to students in Computer Engineering or Electrical Engineering. Offered: W, S]" does nothing
* "Level at least 4A Mechatronics Engineering students only." becomes Level at least 4A Mechatronics Engineering

ARBUS:
* "Arts and Business students." not recognized
* "Cross-listed with AFM 131" needs to be antireq
* **"Antireq: ..., ARBUS 200 taken prior to fall 2013, ..." becomes ..., ARBUS 200, ARBUS 201, ...**
* **"Antireq: ..., ECON/MGMT 344/ARBUS 302, ..." becomes MGMT 344, ARBUS 302**

PHIL:
* "Cross-listed with INDEV 300" should be antireq
* "Not open to students in the Faculty of Mathematics" not recognized
* **"One of PHIL 250A, 250B, ..." becomes PHIL 250, PHIL 250, ...**
* **"PHIL/PSYCH 256" becomes PSYCH 256**
* "Prereq: 0.50 units in PHIL" not handled
* "Antireq: PHIL 371 taken winter 2014" becomes PHIL 371, PHIL 201

VCULT:
* "Cross-listed with FINE 102" should be antireq

PSYCH:
* "Cross-listed with PSYCH 101" should be antireq
* "Honours Psychology students." not recognized
* **"Prereq: PSYCH 211, 212/212R" becomes PSYCH 211, PSYCH 212 or PSYCH 212**
* **"... and one of PSYCH 291 or Level at least 3A." is a tricky case**
* "Psychology average at least 74%" requires a cumulative average
* **"SDS/ISS 250R" becomes ISS 250**
* "Prereq: 1.0 unit of PSYCH"
* **"PSYCH 354/354R or (PSYCH 253/253R and SMF 306);" not handled properly**
* **"Coreq: MATH 103 if no 4U Math." how to handle?**
* "SOC/LS 280" becomes LS 280
* "Antireq: PSYCH 363 (002) taken fall 2019" becomes PSYCH 363, PSYCH 201
* **"Antireq: BUS 408W/498KW" becomes BUS 408W, BUS 498K**

BIOL:
* **"Prereq: BIOL 140/240 and 140/240L" becomes _BIOL 140 or BIOL 240, BIOL 140 or BIOL 240_**
* "Prereq: BIOL 140/240, 140L/240L, ..." also appears as it should be
* "Prereq: BIOL 308 or 309 and CHEM 233 or 237; BIOL 308 or BIOL 309 and co-req CHEM 233 or CHEM 237 for Science and Business/Biotechnology Specialization or Honours Biotechnology/Economics or CS Honours Bioinformatics" is a weird case
* "Prereq: BIOL 240L" becomes BIOL 240
* **"Prereq: BIOL 239 & one of BIOL 266, ..." becomes _BIOL 239 or BIOL 266 or ..._**
* "200-level STAT course" not recognized
* "Cumulative Major Average at least 73%"
* **BIOL 130L, 240L, 335L, 477L not recorded as a course in our db**
* **All ending in L mistaken for course without L**
* **"BIOL 441 prior to Spring 2015" becomes BIOL 441, BIOL 201**

SPCOM:
* "Cross-listed with ENGL 309G, GSJ 309, HIST 309" should be antireq
* **"GENE 199 taken fall 2017 or fall 2018" same as above**
* "Prereq: Computer, Electrical, and Management Engineering students." not recognized
* **"EMLS 101R" becomes EMLS 101**
* **"SPCOM 101 or for Mathematics students one of EMLS 101R, EMLS 102R, ..." has multiple requirements**
* "Level at least 3A or Level at least 2A Philosophy majors"

ACTSC:
* **"and (STAT 220 with a grade of at least 70% or a corequisite of STAT 230 or 240)" needs to have optional coreqs**
* **"Not open to students who have received credit for ACTSC 232." should be antireq not prereq**
* "Cross-listed with AFM 272" should be antireq
* **"Prereq: ACTSC 363, STAT 330, (one of STAT 331, 371, 373);" becomes ACTSC 363 or STAT 330 or STAT 331 or ...**
* **"((STAT 330,333) or STAT 334)" needs options**
* **"ACTSC 431 (taken in or before spring 2020)" becomes ACTSC 431, ACTSC 202**

FINE:
* Nothing appears in Data

ECON:
* Nothing appears in Data