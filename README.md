# Ex04 Time Table
## Date:05.12.2026

## AIM
To write a html webpage page to display your slot timetable.

## ALGORITHM
### STEP 1
Create a Django-admin Interface.

### STEP 2
Create an App inside the Django project.

### STEP 2
Create a static folder uder the created App and insert HTML code.

### STEP 3
Create a simple table using ```<table>``` tag in html with the relevant attributes.

### STEP 4
Add rows using ```<tr>``` tag.

### STEP 5
Add your course schedule using ```<td>``` tag.

### STEP 6
Execute the program using runserver command.

## PROGRAM
```
<html>
    <head>
        <title>Slot Time Table</title>
    </head>
    <body>
        <img src="logo.png" width="780" height="100">
        <table border="3" cellspacing="5" cellpadding="5" align="center" width="780" style="background-color: cyan;">
            <caption>
                <h3 align="center" style="color: black;"><b>SLOT TIME TABLE - U RISHINDER (26008317)</b></h3>
            </caption>
            <tr style="background-color:lightgreen;">
                <th>Day/Time</th>
                <th>Monday</th>
                <th>Tuesday</th>
                <th>Wednesday</th>
                <th>Thursday</th>
                <th>Friday</th>
                <th>Saturday</th>
            </tr>
            <tr>
                <th style="background-color:lightgreen;">08:00 AM - 09:30 AM</th>
                <td align="center">PHY</td>
                <td align="center">MAT</td>
                <td align="center">FWAD</td>
                <td align="center">PHY</td>
                <td align="center">PHY</td>
                <td align="center">PS</td>
            </tr>
             <tr>
                <th style="background-color:lightgreen;">10:00 AM - 11:30 AM</th>
                <td align="center">FWAD</td>
                <td align="center">MAT</td>
                <td colspan="4" align="center">FREE SLOT</td>
            </tr>
             <tr>
                <th style="background-color:lightgreen;">11:30 AM - 01:00 PM</th>
                <td colspan="6" align="center">MENTOR MEET <b>/</b> LUNCH</td>
                </tr>
             <tr>
                <th style="background-color:lightgreen;">01:15 PM - 02:45 PM</th>
                <td align="center">FREE SLOT</td>
                <td align="center">FWAD</td>
                <td align="center">FREE SLOT</td>
                <td align="center">PS</td>
                <td align="center">FREE SLOT</td>
                <td align="center">FREE SLOT</td>
            </tr>
             <tr>
                <th style="background-color:lightgreen;">03:00 PM - 04:30 PM</th>
                <td align="center">EDM</td>
                <td align="center">FREE SLOT</td>
                <td align="center">CDS</td>
                <td align="center">BEEE</td>
                <td align="center">EDM</td>
                <td align="center">FREE SLOT</td>
            </tr>
        </table>
        <br>
        <br>
        <table  border="3" cellspacing="5" cellpadding="5" align="center" width="780">
            <tr>
                <th><b>S.No</b></th>
                <th><b>SUBJECT CODE</b></th>
                <th><b>SUBJECT NAME</b></th>
            </tr>
            <tr>
                <td align="center">1</td>
                <td align="center">19AI414</td>
                <td align="center">Fundamentals of Web Application Development</td>
            </tr>
            <tr>
                <td align="center">2</td>
                <td align="center">19AI301</td>
                <td align="center">Python Programming</td>
            </tr>
            <tr>
                <td align="center">3</td>
                <td align="center">19EY708</td>
                <td align="center">Career Development Skills</td>
            </tr>
            <tr>
                <td align="center">4</td>
                <td align="center">19AI302 </td>
                <td align="center">Engineering Design and Modelling</td>
            </tr>
            <tr>
                <td align="center">5</td>
                <td align="center">19MA201</td>
                <td align="center">Calculus and Matrix Algebra</td>
            </tr>
             <tr>
                <td align="center">6</td>
                <td align="center">19EN105</td>
                <td align="center">Public Speaking</td>
            </tr>
            <tr>
                <td align="center">7</td>
                <td align="center">19EE305</td>
                <td align="center">Basic Electrical, Electronics and Measurement Engineering</td>
            </tr>
             <tr>
                <td align="center">8</td>
                <td align="center">ECA-SCOFT-M</td>
                <td align="center">SCOFT Mentor Meet</td>
            </tr>
        </table>
    </body>
</html>

```

## OUTPUT
<img width="1271" height="781" alt="Screenshot 2026-12-07 181709" src="https://github.com/user-attachments/assets/2493ef63-2b1d-41cd-b23b-755b15b4965d" />


## RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
