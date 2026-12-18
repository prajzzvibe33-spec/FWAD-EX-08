EX-08 Student Slot Schedule using Bootstrap

AIM:

Design a responsive, visually appealing student slot Timetable/Schedule using Bootstrap.

DESIGN STEPS:

Step 1:
Clone the repository from GitHub.

Step 2:
Create a Django project.

Step 3:
Create a New App under the Django project.

Step 4:
Add the Bootstrap CDN link inside the <head> section.

Step 5:
Insert a table element with Bootstrap table classes.

Step 6:
Construct the complete table.

Step 7:
Add a header/footer displaying copyright information.

Step 8:
Publish the website on localhost.

PROGRAM :
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>CAMU Schedule</title>
  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
</head>
<body class="bg-danger-subtle d-flex flex-column min-vh-100">

  <!-- Navigation bar -->
  <nav class="navbar bg-white shadow-sm border-bottom border-danger-subtle border-3">
    <div class="container justify-content-center">
      <span class="navbar-brand mb-0 h1 fw-bold text-danger-emphasis">🌸 CAMU Schedule 🌸</span>
    </div>
  </nav>

  <!-- Main content -->
  <main class="container my-4 my-md-5 flex-grow-1">

    <div class="text-center mb-4">
      <h1 class="h3 fw-bold text-danger-emphasis">📚 My Class Timetable ✨</h1>
      <p class="text-secondary mb-0">Monday to Friday, one cute day at a time</p>
    </div>

    <div class="card border-0 rounded-4 shadow">
      <div class="card-body p-2 p-md-4">
        <div class="table-responsive">
          <table class="table table-bordered table-striped table-hover align-middle text-center mb-0">
            <thead class="table-danger">
              <tr>
                <th scope="col">📅 Day</th>
                <th scope="col">9:00 – 10:00</th>
                <th scope="col">10:00 – 11:00</th>
                <th scope="col">11:15 – 12:15</th>
                <th scope="col">🍱 1:15 – 2:15</th>
                <th scope="col">2:15 – 3:15</th>
              </tr>
            </thead>
            <tbody>
              <tr>
                <th scope="row" class="table-danger">Monday</th>
                <td><span class="badge rounded-pill text-bg-primary fw-normal fs-6">💻 Data Structures</span></td>
                <td><span class="badge rounded-pill text-bg-warning fw-normal fs-6">➗ Mathematics</span></td>
                <td><span class="badge rounded-pill text-bg-success fw-normal fs-6">🗄️ DBMS</span></td>
                <td><span class="badge rounded-pill text-bg-danger fw-normal fs-6">🐍 Python Lab</span></td>
                <td><span class="badge rounded-pill text-bg-danger fw-normal fs-6">🐍 Python Lab</span></td>
              </tr>
              <tr>
                <th scope="row" class="table-danger">Tuesday</th>
                <td><span class="badge rounded-pill text-bg-info fw-normal fs-6">🖥️ Operating Systems</span></td>
                <td><span class="badge rounded-pill text-bg-primary fw-normal fs-6">💻 Data Structures</span></td>
                <td><span class="badge rounded-pill text-bg-warning fw-normal fs-6">➗ Mathematics</span></td>
                <td><span class="badge rounded-pill text-bg-secondary fw-normal fs-6">💬 Communication Skills</span></td>
                <td><span class="badge rounded-pill text-bg-light border fw-normal fs-6">📖 Library</span></td>
              </tr>
              <tr>
                <th scope="row" class="table-danger">Wednesday</th>
                <td><span class="badge rounded-pill text-bg-success fw-normal fs-6">🗄️ DBMS</span></td>
                <td><span class="badge rounded-pill text-bg-info fw-normal fs-6">🖥️ Operating Systems</span></td>
                <td><span class="badge rounded-pill text-bg-primary fw-normal fs-6">💻 Data Structures</span></td>
                <td><span class="badge rounded-pill text-bg-success fw-normal fs-6">🧪 DBMS Lab</span></td>
                <td><span class="badge rounded-pill text-bg-success fw-normal fs-6">🧪 DBMS Lab</span></td>
              </tr>
              <tr>
                <th scope="row" class="table-danger">Thursday</th>
                <td><span class="badge rounded-pill text-bg-warning fw-normal fs-6">➗ Mathematics</span></td>
                <td><span class="badge rounded-pill text-bg-success fw-normal fs-6">🗄️ DBMS</span></td>
                <td><span class="badge rounded-pill text-bg-info fw-normal fs-6">🖥️ Operating Systems</span></td>
                <td><span class="badge rounded-pill text-bg-primary fw-normal fs-6">💻 Data Structures</span></td>
                <td><span class="badge rounded-pill text-bg-dark fw-normal fs-6">🤝 Mentoring</span></td>
              </tr>
              <tr>
                <th scope="row" class="table-danger">Friday</th>
                <td><span class="badge rounded-pill text-bg-secondary fw-normal fs-6">💬 Communication Skills</span></td>
                <td><span class="badge rounded-pill text-bg-warning fw-normal fs-6">➗ Mathematics</span></td>
                <td><span class="badge rounded-pill text-bg-info fw-normal fs-6">🖥️ Operating Systems</span></td>
                <td><span class="badge rounded-pill text-bg-light border fw-normal fs-6">🏏 Sports</span></td>
                <td><span class="badge rounded-pill text-bg-light border fw-normal fs-6">🎭 Clubs</span></td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>
    </div>

  </main>

  <!-- Footer -->
  <footer class="bg-white border-top border-danger-subtle border-3 text-center py-3 mt-auto">
    <div class="container">
      <small class="text-danger-emphasis fw-semibold">Made with 💖 by Jai Prajana</small>
    </div>
  </footer>

</body>
</html>

OUTPUT:
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/5415e7eb-4bc4-43a8-9748-1f75e349a374" />


RESULT:
A responsive, visually appealing student slot Timetable/Schedule web page using Bootstrap was designed successfully.
