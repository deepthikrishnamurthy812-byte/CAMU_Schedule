# Ex08 CAMU Schedule using Bootstrap
## Date: 18.12.2026

## AIM:
To design a responsive and visually appealing CAMU Schedule using Bootstrap.

## DESIGN STEPS:

### Step 1:
Clone the repository from GitHub.

### Step 2:
Create Django Admin project.

### Step 3:
Create a New App under the Django Admin project.

### Step 4:
Add the Bootstrap CDN link inside the ```<head>``` section.

### Step 5:
Insert a table element with Bootstrap table classes.

### Step 6:
Construct the complete table.

### Step 7:
Add a header/footer displaying copyright information.

### Step 8:
Publish the website in the LocalHost.

## PROGRAM :

<!DOCTYPE html>
<html>
<head>
    <title>College Timetable</title>

    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <!-- Bootstrap CDN -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css"
          rel="stylesheet">

    <style>
        body {
            background-color: #e1f0dc;
            font-family: Arial, sans-serif;
            margin: 0;
            padding: 0;
        }

        h2 {
            text-align: center;
            color: #222;
            margin: 15px;
            font-size: 28px;
        }

        .container-fluid {
            padding: 15px;
        }

        table {
            width: 100%;
            margin-bottom: 25px;
        }

        th {
            background-color: #337eb5 !important;
            color: white !important;
            font-weight: bold;
        }

        td, th {
            padding: 12px !important;
            border: 1px solid #ddd;
            font-size: 16px;
        }

        /* Timetable row colors */
        .green {
            background-color: #e2f0d9 !important;
        }

        .yellow {
            background-color: #fcf8e3 !important;
        }

        .pink {
            background-color: #f2dede !important;
        }

        .blue {
            background-color: #d9edf7 !important;
        }

        footer {
            background-color: #337eb5;
            color: white;
            text-align: center;
            padding: 15px;
            margin-top: 20px;
        }
    </style>
</head>

<body>

<div class="container-fluid">

    <h2>SCHEDULE: DEEPTHI K (26010361)</h2>

    <!-- Weekly Timetable -->
    <div class="table-responsive">

        <table class="table table-bordered">

            <thead>
                <tr>
                    <th>Day/Time</th>
                    <th>Monday</th>
                    <th>Tuesday</th>
                    <th>Wednesday</th>
                    <th>Thursday</th>
                    <th>Friday</th>
                    <th>Saturday</th>
                </tr>
            </thead>

            <tbody>

                <tr class="green">
                    <td>8-9.30</td>
                    <td>PYT</td>
                    <td>PYT</td>
                    <td>PYT</td>
                    <td>CE</td>
                    <td>CE</td>
                    <td>FREE</td>
                </tr>

                <tr class="yellow">
                    <td>9.45-11.15</td>
                    <td>WEB</td>
                    <td>CDS</td>
                    <td>FREE</td>
                    <td>FREE</td>
                    <td>FREE</td>
                    <td>EDM</td>
                </tr>

                <tr class="pink">
                    <td>11.15-12.00</td>
                    <td>LUNCH</td>
                    <td>LUNCH</td>
                    <td>LUNCH</td>
                    <td>LUNCH</td>
                    <td>LUNCH</td>
                    <td>LUNCH</td>
                </tr>

                <tr class="blue">
                    <td>12.15-1.00</td>
                    <td>MENTOR MEET</td>
                    <td>MENTOR MEET</td>
                    <td>MENTOR MEET</td>
                    <td>MENTOR MEET</td>
                    <td>MENTOR MEET</td>
                    <td>MENTOR MEET</td>
                </tr>

                <tr class="green">
                    <td>1.15-2.45</td>
                    <td>FREE</td>
                    <td>FREE</td>
                    <td>FREE</td>
                    <td>EDM</td>
                    <td>FREE</td>
                    <td>MAT</td>
                </tr>

                <tr class="yellow">
                    <td>3.00-4.30</td>
                    <td>FREE</td>
                    <td>FREE</td>
                    <td>FREE</td>
                    <td>WEB</td>
                    <td>BEEE</td>
                    <td>WEB</td>
                </tr>

            </tbody>
        </table>

    </div>

    <!-- Subject Details Table -->
    <div class="table-responsive">

        <table class="table table-bordered">

            <thead>
                <tr>
                    <th>S. No.</th>
                    <th>Subject Code</th>
                    <th>Subject Name</th>
                </tr>
            </thead>

            <tbody>

                <tr class="blue">
                    <td>1.</td>
                    <td>19AI301</td>
                    <td>Python Programming (PYT)</td>
                </tr>

                <tr class="green">
                    <td>2.</td>
                    <td>19AI414</td>
                    <td>Fundamentals of Web Application Development (WEB)</td>
                </tr>

                <tr class="pink">
                    <td>3.</td>
                    <td>19AI302</td>
                    <td>Engineering Design and Modelling (EDM)</td>
                </tr>

                <tr class="yellow">
                    <td>4.</td>
                    <td>19EN101</td>
                    <td>Communicative English (CE)</td>
                </tr>

                <tr class="green">
                    <td>5.</td>
                    <td>19EE305</td>
                    <td>Basic Electrical, Electronics and Measurement Engineering (BEEE)</td>
                </tr>

                <tr class="blue">
                    <td>6.</td>
                    <td>19MA211</td>
                    <td>Statistics and Numerical Methods (MAT)</td>
                </tr>

                <tr>
                    <td>7.</td>
                    <td>19EY708</td>
                    <td>Career Development Skills (CDS)</td>
                </tr>

            </tbody>
        </table>

    </div>

</div>

<!-- Footer -->
<footer>
    <p>© 2026 Deepthi K | College Timetable</p>
    <p>All Rights Reserved.</p>
</footer>

</body>
</html>


## OUTPUT:
<img width="1919" height="874" alt="image" src="https://github.com/user-attachments/assets/a80d095e-232f-4d09-89b8-a2e9eeddf351" />


## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
