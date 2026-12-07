# Ex04 Slot Time Table
## Date: 05.12.2026
## Name: Dharshan V
## Ref.No: 26018159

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

slot.html
[
<!DOCTYPE html>
<html> 
<head>
    <title>Timetable</title>
</head>            
<title>Google <div class="Timetable"></div></title>
    <body> 
      <h3 align="center">  SLOT TIME TABLE - DHARSHAN.V [26018159] </h3>
        <table align="center" border="5" cellpadding="6" cellspacing="2" bgcolor="cyan">
        <tr>
          <th bgcolor="yellow">Day</th>    
          <th bgcolor="yellow">8.00 TO 9.30</th>
          <th bgcolor="yellow">9.45 TO 11.15</th>
          <th bgcolor="yellow">11.15 TO 1.15</th>
          <th bgcolor="yellow">1.15 TO 2.45</th>
          <th bgcolor="yellow">3.00 TO 4.30</th>
        </tr>
        <tr>
           <th bgcolor="yellow">MONDAY </th>
           <td>PYTHON  </td>
           <td>WEB    </td>
           <td rowspan="5">L<br>U<br>N<br>C<br>H </td>
           <td>JAPANESE</td>
           <td>FREE SLOT</td>
        </tr>
        <tr>
            <th bgcolor="yellow">TUESDAY  </th>
            <td>PYTHON</td>
            <td>CALCULUS</td>
            <td>SOFTWARE</td>
            <td>FREE SLOT</td>
         </tr> 
         <tr>
            <th bgcolor="yellow">WEDNESDAY </th>
            <td>WEB</td>
            <td>FREE SLOT </td>
            <td>PYTHON </td>
            <td>FREE SLOT </td>
         </tr> 
         <tr>
            <th bgcolor="yellow">THURSDAY  </th>
            <td>WEB </td>
            <td>JAPANESE</td>
            <td>EDM  </td>
            <td>BEEE</td>
         </tr>
          <tr>
            <th bgcolor="yellow">FRIDAY    </th>
            <td>EDM  </td>
            <td>FREE SLOT    </td>
            <td>SOFTWARE  </td>
            <td>CALCULUS</td>
         </tr>
         <tr>
            <th bgcolor="yellow">SATURDAY  </th>
            <td colpan="6">WEEK-OFF</td>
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
            <td>26ODJ156</td>
            <td>PYTHON PROGRAMMING</td>
         </tr>
         <tr>
             <th>2.</th>
             <td>26ODJ145</td>
             <td>FUNDAMENTAL WEB APP DEVELOPMENT</td>
          </tr> 
          <tr>
             <th>3.</th>
             <td>26ODJ185</td>
             <td>ENGINEERING DESIGN AND MODELLILNG</td>
          </tr> 
          <tr>
             <th>4.</th>
             <td>26ODJ084</td>
             <td>BASIC EEE</td>
          </tr>
           <tr>
             <th>5.</th>
             <td>26ODJ036</td>
             <td>CALCULUS AND MATRICES</td>
          </tr>
          <tr>
             <th>6.</th>
             <td>26ODJ064</td>
             <td>JAPANESE</td>
          </tr>
          <tr>
             <th>7.</th>
             <td>26ODJ165</td>
             <td>SOFTWARE ENGINEERING</td>
          </tr>
         </table>   
    </body>
</html>
]

## OUTPUT
![alt text](<EXP 4 OP.png>)

## RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
