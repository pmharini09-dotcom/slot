# Ex04 Time Table
## Date: 2/11/2026

## AIM
To write a html webpage page to display your slot timetable.

## ALGORITHM
### STEP 1
Create a Django-admin Interface.

### STEP 2
Create a static folder and inert HTML code.

### STEP 3
Create a simple table using ```<table>``` tag in html.

### STEP 4
Add header row using ```<th>``` tag.

### STEP 5
Add your timetable using ```<td>``` tag.

### STEP 6
Execute the program using runserver command.

## PROGRAM
```
<!DOCTYPE html>
<html>
<head>
    <title>Slot Timetable</title>
</head>
<body>
    <h1 align="center">SLOT TIMETABLE</h1>
    <table border="1" align="center" cellpadding="10">
        <tr>
            <th>Day / Time</th>
            <th>9:00 - 10:00</th>
            <th>10:00 - 11:00</th>
            <th>11:00 - 12:00</th>
            <th>12:00 - 1:00</th>
        </tr>
        <tr>
            <td>Monday</td>
            <td>Python</td>
            <td>DBMS</td>
            <td>OS</td>
            <td>Maths</td>
        </tr>
        <tr>
            <td>Tuesday</td>
            <td>DBMS</td>
            <td>Python</td>
            <td>Maths</td>
            <td>OS</td>
        </tr>
        <tr>
            <td>Wednesday</td>
            <td>OS</td>
            <td>Maths</td>
            <td>Python</td>
            <td>DBMS</td>
        </tr>
    </table>
</body>
</html>
```

## OUTPUT
<img width="1871" height="946" alt="Screenshot 2026-12-03 182035" src="https://github.com/user-attachments/assets/05673846-cf62-43ed-af55-451675fd5641" />


## RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
