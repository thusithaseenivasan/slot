# Ex03 Time Table
## Date:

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
    <title>Timetable</title>
</head>            
<title>Google <div class="Timetable"></div></title>
    <body> 
     <center> 
     <img src="/logo.png" height="150" width="800">
     </center>
      <h3 align="center">  SLOT TIME TABLE - STUDENT NAME ( ROLL NO. ) </h3>
        <table align="center" border="5" cellpadding="6" cellspacing="2" bgcolor="cyan">
        <tr>
          <th bgcolor="brown">Day</th>    
          <th bgcolor="brown">8-10</th>
          <th bgcolor="brown">10-12</th>
          <th bgcolor="brown">12-1</th>
          <th bgcolor="brown">1-3</th>
          <th bgcolor="brown">3-5</th>
        </tr>
        <tr>
           <th bgcolor="brown">MONDAY </th>
           <td>EDM  </td>
           <td>DIGITAL ELECTRONICS   </td>
           <td rowspan="6">L<br>U<br>N<br>C<br>H </td>
           <td>WEBAPP   </td>
           <td>FREE SLOT  </td>
        </tr>
        <tr>
            <th bgcolor="brown">TUESDAY  </th>
            <td>FREE SLOT </td>
            <td>CALCULUS</td>
            <td>CALCULUS  </td>
            <td>FREE SLOT </td>
         </tr> 
         <tr>
            <th bgcolor="brown">WEDNESDAY </th>
            <td>EDM </td>
            <td>FREE SLOT </td>
            <td>FREE SLOT  </td>
            <td>PYTHON </td>
         </tr> 
         <tr>
            <th bgcolor="brown">THURSDAY  </th>
            <td> DIGITAL ELECTRONICS</td>
            <td>WEBAPP</td>
            <td>GERMAN  </td>
            <td>FREE SLOT </td>
         </tr>
          <tr>
            <th bgcolor="brown">FRIDAY    </th>
            <td>FREE SLOT  </td>
            <td>FREE SLOT  </td>
            <td>WEBAPP </td>
            <td>PYTHON </td>
         </tr>
         <tr>
            <th bgcolor="BROWN">SATURDAY  </th>
            <td>FREE SLOT</td>
            <td>FREE SLOT </td>
            <td>GERMAN </td>
            <td>PYTHON </td>
         </tr>
        </table>
        <br> 
        <table border="5" cellpadding="7" cellspacing="2" align="center">
         <tr>
           <th><h4>S.NO</h4></th>    
           <th><h4>SUBJECT CODE </h4></th>
           <th><h4>SUBJECT NAME </h4></th>
         </tr>
         <tr>
            <th>1.</th>
            <td>4S3-1</td>
            <td>PYTHON PROGRAMMING  </td>
         </tr>
         <tr>
             <th>2.</th>
             <td>4V1-2</td>
             <td>BASIC GERMAN  </td>
          </tr> 
          <tr>
             <th>3.</th>
             <td>4I3-1</td>
             <td>DIGITAL ELECTRONICS </td>
          </tr> 
          <tr>
             <th>4.</th>
             <td>4L1-1</td>
             <td>FUNDAMENDALS OF WEB APPLICATION DEVELOPMENT </td>
          </tr>
           <tr>
             <th>5.</th>
             <td>4M3-1</td>
             <td>CALCULUS AND MATRIX ALGEBRA  </td>
          </tr>
          <tr>
             <th>6.</th>
             <td>6J1-1</td>
             <td>ENGINEERING DESIGNING AND MODELLING   </td>
          </tr>
         </table>   
    </body>
</html>

```

## OUTPUT
<img width="1022" height="591" alt="Screenshot 2026-12-10 100936" src="https://github.com/user-attachments/assets/fa44af87-4c06-40a4-a89e-8949f0c8a595" />


## RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
