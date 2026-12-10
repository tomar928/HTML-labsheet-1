# HTML-labsheet-1
HTML
# HTML PRACTICAL FILE (Q1–Q10)

## Q1. Personal Information Webpage

```html
<!DOCTYPE html>
<html>
<head>
<title>My Introduction</title>
</head>
<body>
<h1>My Personal Information</h1>
<h2>Name: Aryan Tomar</h2>
<p><b>Course:</b> BCA</p>
<p><b>Semester:</b> 1st Semester</p>
<p><b>College:</b> My College</p>
<h3>About Myself</h3>
<p>Hello! My name is <b>Aryan Tomar</b>.<br>
I am a student of <i>Bachelor of Computer Applications</i>.<br>
I am interested in programming and web development.<br>
<u>My goal is to become a software developer.</u></p>
</body>
</html>
```

## Q2. HTML Text Formatting Tags

```html
<!DOCTYPE html>
<html>
<head>
<title>Text Formatting Tags</title>
</head>
<body>
<h1>Heading 1</h1>
<h2>Heading 2</h2>
<h3>Heading 3</h3>
<h4>Heading 4</h4>
<h5>Heading 5</h5>
<h6>Heading 6</h6>
<p><b>Bold Text</b></p>
<p><strong>Strong Text</strong></p>
<p><i>Italic Text</i></p>
<p><em>Emphasized Text</em></p>
<p><u>Underlined Text</u></p>
<p><mark>Highlighted Text</mark></p>
<p>Water Formula: H<sub>2</sub>O</p>
<p>Math Formula: X<sup>2</sup> + Y<sup>2</sup></p>
</body>
</html>
```

## Q3. Unordered List of Programming Languages

```html
<!DOCTYPE html>
<html>
<head>
<title>Programming Languages</title>
</head>
<body>
<h1>Programming Languages</h1>
<h3>Disc Style</h3>
<ul type="disc">
<li>C</li>
<li>C++</li>
<li>Java</li>
<li>Python</li>
<li>JavaScript</li>
</ul>
<h3>Circle Style</h3>
<ul type="circle">
<li>C</li>
<li>C++</li>
<li>Java</li>
</ul>
<h3>Square Style</h3>
<ul type="square">
<li>Python</li>
<li>JavaScript</li>
</ul>
</body>
</html>
```

## Q4. Steps to Create an HTML Webpage

```html
<!DOCTYPE html>
<html>
<head>
<title>HTML Steps</title>
</head>
<body>
<h1>Steps to Create an HTML Webpage</h1>
<ol>
<li>Open Notepad.</li>
<li>Write the basic HTML structure.</li>
<li>Add the head and title tags.</li>
<li>Add the body tag.</li>
<li>Write headings and paragraphs.</li>
<li>Save the file with .html extension.</li>
<li>Open the file in a web browser.</li>
</ol>
</body>
</html>
```

## Q5. College Courses Using Nested Lists

```html
<!DOCTYPE html>
<html>
<head>
<title>College Courses</title>
</head>
<body>
<h1>Courses Offered by College</h1>
<ol>
<li>BCA
<ul>
<li>Computer Fundamentals</li>
<li>Programming in C</li>
<li>Mathematics</li>
<li>Web Designing</li>
</ul>
</li>
<li>BBA
<ul>
<li>Business Management</li>
<li>Marketing</li>
<li>Accounting</li>
<li>Economics</li>
</ul>
</li>
<li>B.Com
<ul>
<li>Financial Accounting</li>
<li>Business Law</li>
<li>Economics</li>
<li>Taxation</li>
</ul>
</li>
<li>BA
<ul>
<li>English</li>
<li>History</li>
<li>Political Science</li>
<li>Geography</li>
</ul>
</li>
</ol>
</body>
</html>
```

## Q6. Student Information Table

```html
<!DOCTYPE html>
<html>
<head>
<title>Student Information</title>
</head>
<body>
<h1>Student Information Table</h1>
<table border="1" cellpadding="10">
<tr>
<th>Student ID</th>
<th>Name</th>
<th>Course</th>
<th>Semester</th>
<th>Marks</th>
</tr>
<tr>
<td>101</td>
<td>Aryan</td>
<td>BCA</td>
<td>1st</td>
<td>85</td>
</tr>
<tr>
<td>102</td>
<td>Rahul</td>
<td>BBA</td>
<td>2nd</td>
<td>80</td>
</tr>
<tr>
<td>103</td>
<td>Aman</td>
<td>B.Com</td>
<td>1st</td>
<td>78</td>
</tr>
<tr>
<td>104</td>
<td>Rohit</td>
<td>BA</td>
<td>3rd</td>
<td>90</td>
</tr>
</table>
</body>
</html>
```

## Q7. College Timetable Using Rowspan and Colspan

```html
<!DOCTYPE html>
<html>
<head>
<title>College Timetable</title>
</head>
<body>
<h1>College Time Table</h1>
<table border="1" cellpadding="10">
<tr>
<th colspan="6">BCA Class Timetable</th>
</tr>
<tr>
<th>Day</th>
<th>9-10 AM</th>
<th>10-11 AM</th>
<th>11-12 PM</th>
<th>12-1 PM</th>
<th>1-2 PM</th>
</tr>
<tr>
<td>Monday</td>
<td>HTML</td>
<td>Maths</td>
<td>Java</td>
<td rowspan="5">Lunch Break</td>
<td>English</td>
</tr>
<tr>
<td>Tuesday</td>
<td>C Programming</td>
<td>HTML</td>
<td>Maths</td>
<td>Computer Lab</td>
</tr>
<tr>
<td>Wednesday</td>
<td>Java</td>
<td>English</td>
<td>HTML</td>
<td>Maths</td>
</tr>
<tr>
<td>Thursday</td>
<td>Maths</td>
<td>Java</td>
<td>C Programming</td>
<td>English</td>
</tr>
<tr>
<td>Friday</td>
<td>HTML</td>
<td>Computer Lab</td>
<td>Java</td>
<td>Sports</td>
</tr>
</table>
</body>
</html>
```

## Q8. Display College Logo and Images

```html
<!DOCTYPE html>
<html>
<head>
<title>Images in HTML</title>
</head>
<body>
<h1>College and Course Images</h1>
<h2>College Logo</h2>
<img src="logo.png" width="150" height="150" alt="College Logo">
<h2>Course Related Image</h2>
<img src="computer.jpg" width="300" height="200" alt="Computer Course Image">
<h2>Nature Image</h2>
<img src="nature.jpg" width="300" height="200" alt="Nature Image">
</body>
</html>
```

## Q9. Student Registration Form

```html
<!DOCTYPE html>
<html>
<head>
<title>Student Registration Form</title>
</head>
<body>
<h1>Student Registration Form</h1>
<form>
Name:
<input type="text" name="name" required>
<br><br>
Email:
<input type="email" name="email" required>
<br><br>
Password:
<input type="password" name="password" required>
<br><br>
Gender:
<input type="radio" name="gender" value="Male"> Male
<input type="radio" name="gender" value="Female"> Female
<input type="radio" name="gender" value="Other"> Other
<br><br>
Date of Birth:
<input type="date" name="dob">
<br><br>
Course:
<select name="course">
<option>BCA</option>
<option>BBA</option>
<option>B.Com</option>
<option>BA</option>
</select>
<br><br>
Hobbies:
<input type="checkbox" name="hobby" value="Reading"> Reading
<input type="checkbox" name="hobby" value="Sports"> Sports
<input type="checkbox" name="hobby" value="Music"> Music
<br><br>
Address:
<br>
<textarea name="address" rows="4" cols="30"></textarea>
<br><br>
<input type="submit" value="Submit">
<input type="reset" value="Reset">
</form>
</body>
</html>
```

## Q10. Complete College Admission Webpage

```html
<!DOCTYPE html>
<html>
<head>
<title>College Admission Page</title>
</head>
<body>
<h1 align="center">ABC College</h1>
<h2 align="center">Welcome to ABC College</h2>
<hr>

<h2>About Our College</h2>
<p>ABC College is one of the best educational institutions.
Our college provides quality education and a good learning
environment for students. We offer various undergraduate
courses with experienced teachers.</p>

<h2>Our Courses</h2>
<ul>
<li>BCA - Bachelor of Computer Applications</li>
<li>BBA - Bachelor of Business Administration</li>
<li>B.Com - Bachelor of Commerce</li>
<li>BA - Bachelor of Arts</li>
</ul>

<h2>College Images</h2>
<img src="college.jpg" width="300" height="200" alt="College Building">
<img src="computer.jpg" width="300" height="200" alt="Computer Lab">

<h2>Course Details</h2>
<table border="1" cellpadding="10">
<tr>
<th>Course</th>
<th>Duration</th>
<th>Eligibility</th>
</tr>
<tr>
<td>BCA</td>
<td>3 Years</td>
<td>12th Pass</td>
</tr>
<tr>
<td>BBA</td>
<td>3 Years</td>
<td>12th Pass</td>
</tr>
<tr>
<td>B.Com</td>
<td>3 Years</td>
<td>12th Pass</td>
</tr>
<tr>
<td>BA</td>
<td>3 Years</td>
<td>12th Pass</td>
</tr>
</table>

<h2>Admission Registration Form</h2>
<form>
Student Name:
<input type="text" name="name" required>
<br><br>
Email:
<input type="email" name="email" required>
<br><br>
Password:
<input type="password" name="password">
<br><br>
Gender:
<input type="radio" name="gender" value="Male"> Male
<input type="radio" name="gender" value="Female"> Female
<br><br>
Date of Birth:
<input type="date" name="dob">
<br><br>
Select Course:
<select name="course">
<option>BCA</option>
<option>BBA</option>
<option>B.Com</option>
<option>BA</option>
</select>
<br><br>
Address:
<br>
<textarea rows="4" cols="30"></textarea>
<br><br>
<input type="submit" value="Apply Now">
<input type="reset" value="Reset">
</form>

<hr>
<h3 align="center">Thank You for Visiting ABC College</h3>
<p align="center">Contact: abccollege@gmail.com</p>
</body>
</html>
```

**END OF HTML PRACTICAL FILE**
