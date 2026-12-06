# Ex08 CAMU Schedule using Bootstrap
## Date:4/12/2026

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
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css"
    rel="stylesheet">
</head>

<body>

    <!-- Navigation Bar -->
    <nav class="navbar navbar-dark bg-primary">
        <div class="container">
            <a class="navbar-brand fw-bold" href="#">
                CAMU Schedule
            </a>
        </div>
    </nav>

    <!-- Main Container -->
    <div class="container mt-5">

        <!-- Heading -->
        <h2 class="text-center mb-4">
            Class Timetable
        </h2>

        <h5 class="text-center text-secondary mb-4">
            B.Tech Artificial Intelligence and Data Science
        </h5>

        <!-- Responsive Table -->
        <div class="table-responsive">

            <table class="table table-bordered table-striped table-hover text-center">

                <!-- Table Header -->
                <thead class="table-dark">
                    <tr>
                        <th>Day</th>
                        <th>Period 1</th>
                        <th>Period 2</th>
                        <th>Period 3</th>
                    </tr>
                </thead>

                <!-- Table Body -->
                <tbody>

                    <tr>
                        <th>Monday</th>
                        <td>Web Application</td>
                        <td>Computer Architecture</td>
                        <td>Library</td>
                    </tr>

                    <tr>
                        <th>Tuesday</th>
                        <td>Web Application</td>
                        <td>Cyber Law</td>
                        <td>EDM</td>
                    </tr>

                    <tr>
                        <th>Wednesday</th>
                        <td>Cyber Law</td>
                        <td>Python</td>
                        <td>Library</td>
                    </tr>

                    <tr>
                        <th>Thursday</th>
                        <td>Mathematics</td>
                        <td>Japanese</td>
                        <td>Computer Architecture</td>
                    </tr>

                    <tr>
                        <th>Friday</th>
                        <td>Mathematics</td>
                        <td>Japanese</td>
                        <td>Python</td>
                    </tr>

                    <tr>
                        <th>Saturday</th>
                        <td>Python</td>
                        <td>EDM</td>
                        <td>Web Application</td>
                    </tr>

                </tbody>

            </table>

        </div>

    </div>

    <!-- Footer -->
    <footer class="bg-dark text-white text-center p-3 mt-5">
        <p class="mb-0">
            Created by Nithish R | B.Tech AIDS
        </p>
    </footer>

    <!-- Bootstrap JavaScript -->
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js">
    </script>

</body>
</html>

```


## OUTPUT:
![alt text](image.png)

## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
