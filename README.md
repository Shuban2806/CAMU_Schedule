# Ex08 CAMU Schedule using Bootstrap
## Date:
6/12/2026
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

<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>CAMU Schedule</title>
  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
</head>
<body>
  <nav class="navbar navbar-dark bg-primary px-4">
    <span class="navbar-brand fs-4">CAMU Schedule</span>
    <span class="navbar-text text-white">Your Name</span>
  </nav>

  <main class="container my-4">
    <h1 class="text-center mb-4">Class Timetable</h1>

    <div class="table-responsive">
      <table class="table table-bordered table-striped table-hover text-center align-middle">
        <thead class="table-primary">
          <tr>
            <th>Day</th>
            <th>9:00–9:50</th>
            <th>10:00–10:50</th>
            <th>11:00–11:50</th>
            <th>1:00–1:50</th>
          </tr>
        </thead>
        <tbody>
          <tr><th>Monday</th><td>Math</td><td>English</td><td>Science</td><td>History</td></tr>
          <tr><th>Tuesday</th><td>Science</td><td>Math</td><td>History</td><td>English</td></tr>
          <tr><th>Wednesday</th><td>English</td><td>History</td><td>Math</td><td>Science</td></tr>
          <tr><th>Thursday</th><td>History</td><td>Science</td><td>English</td><td>Math</td></tr>
          <tr><th>Friday</th><td>Math</td><td>Science</td><td>English</td><td>History</td></tr>
        </tbody>
      </table>
    </div>
  </main>

  <footer class="bg-light text-center py-3">
    <p class="mb-0">Created by Your Name</p>
  </footer>
</body>
</html>

## OUTPUT:

<img width="1915" height="1077" alt="image" src="https://github.com/user-attachments/assets/ffdaee60-dda9-4e40-a668-d4ecb01f51ce" />


## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
