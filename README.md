# Ex08 CAMU Schedule using Bootstrap
## Date:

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
```

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>CAMU Schedule</title>

    <!-- Bootstrap CSS -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
</head>
<body>

    <!-- Navigation Bar -->
    <nav class="navbar navbar-dark bg-primary">
        <div class="container">
            <a class="navbar-brand" href="#">CAMU Schedule</a>
        </div>
    </nav>

    <!-- Main Content -->
    <div class="container mt-5">
        <h2 class="text-center mb-4">Class Timetable</h2>

        <div class="table-responsive">
            <table class="table table-bordered table-striped table-hover text-center">
                <thead class="table-primary">
                    <tr>
                        <th>Day</th>
                        <th>8:00 - 10:00</th>
                        <th>10:00 - 12:00</th>
                        <th>1:00 - 3:00</th>
                        <th>3:00 - 5:00</th>
                    </tr>
                </thead>

                <tbody>
                    <tr>
                        <th>Monday</th>
                        <td>-</td>
                        <td>Web Development</td>
                        <td>-</td>
                        <td>-</td>
                    </tr>

                    <tr>
                        <th>Tuesday</th>
                        <td>-</td>
                        <td>Python</td>
                        <td>Mathematics</td>
                        <td>-</td>
                    </tr>

                    <tr>
                        <th>Wednesday</th>
                        <td>Mathematics</td>
                        <td>-</td>
                        <td>-</td>
                        <td>-</td>
                    </tr>

                    <tr>
                        <th>Thursday</th>
                        <td>EDM</td>
                        <td>Python</td>
                        <td>Cyber Law</td>
                        <td>Web Development</td>
                    </tr>

                    <tr>
                        <th>Friday</th>
                        <td>EDM</td>
                        <td>-</td>
                        <td>-</td>
                        <td>BEEE</td>
                    </tr>

                    <tr>
                        <th>Saturday</th>
                        <td>Cyber Law</td>
                        <td>Python</td>
                        <td>-</td>
                        <td>Web Development</td>
                    </tr>
                </tbody>
            </table>
        </div>
    </div>

    <!-- Footer -->
    <footer class="bg-primary text-white text-center p-3 mt-5">
        Created by Kishore
    </footer>

</body>
</html>


```

## OUTPUT:

![alt text](<Screenshot 2026-12-19 010203.png>)

## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.

