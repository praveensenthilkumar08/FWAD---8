# FWAD---8
Ex08 CAMU Schedule using Bootstrap
PROGRAM

Commands (Steps 1–3)

bash
git clone <your-github-repository-url>
cd <repository-folder>
django-admin startproject scheduleproject .
python manage.py startapp camuapp

scheduleproject/settings.py: register the app

python
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'camuapp',
]

camuapp/views.py

python
from django.shortcuts import render


def schedule(request):
    return render(request, 'camuapp/schedule.html')

camuapp/urls.py (create this file)

python
from django.urls import path
from . import views

urlpatterns = [
    path('', views.schedule, name='schedule'),
]

scheduleproject/urls.py

python
from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path('admin/', admin.site.urls),
    path('', include('camuapp.urls')),
]

camuapp/templates/camuapp/schedule.html (create the templates/camuapp folders inside the app)

html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>CAMU Schedule</title>
  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
</head>
<body class="bg-light">

  <header class="bg-primary text-white text-center py-3 mb-4">
    <h1 class="h3 mb-0">CAMU Class Schedule</h1>
    <small>III Year B.E. CSE | Semester V</small>
  </header>

  <div class="container">
    <div class="table-responsive shadow-sm">
      <table class="table table-bordered table-striped table-hover text-center align-middle mb-0">
        <thead class="table-dark">
          <tr>
            <th>Day</th>
            <th>09:00 - 09:50</th>
            <th>09:50 - 10:40</th>
            <th>10:50 - 11:40</th>
            <th>11:40 - 12:30</th>
            <th>01:30 - 02:20</th>
            <th>02:20 - 03:10</th>
            <th>03:10 - 04:00</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <th class="table-primary">Monday</th>
            <td>Web Technology</td><td>DBMS</td><td>Python</td><td>Maths</td>
            <td colspan="3" class="table-warning">Web Technology Lab</td>
          </tr>
          <tr>
            <th class="table-primary">Tuesday</th>
            <td>Data Structures</td><td>Web Technology</td><td>Networks</td><td>DBMS</td>
            <td>Python</td><td>Maths</td><td>Library</td>
          </tr>
          <tr>
            <th class="table-primary">Wednesday</th>
            <td>Maths</td><td>Python</td><td>Data Structures</td><td>Networks</td>
            <td colspan="3" class="table-warning">DBMS Lab</td>
          </tr>
          <tr>
            <th class="table-primary">Thursday</th>
            <td>Networks</td><td>Maths</td><td>Web Technology</td><td>Data Structures</td>
            <td>DBMS</td><td>Python</td><td>Mentoring</td>
          </tr>
          <tr>
            <th class="table-primary">Friday</th>
            <td>DBMS</td><td>Data Structures</td><td>Maths</td><td>Web Technology</td>
            <td>Networks</td><td>Python</td><td>Sports</td>
          </tr>
        </tbody>
      </table>
    </div>
    <p class="text-muted small mt-2">Lunch break: 12:30 - 01:30</p>
  </div>

  <footer class="bg-dark text-white text-center py-3 mt-5">
    &copy; 2026 CAMU Schedule. All rights reserved.
  </footer>

</body>
</html>

Run on localhost (Step 8)

bash
python manage.py runserver

Open http://127.0.0.1:8000/ in a browser.

How the steps map to the code:

Step 4: the Bootstrap CDN <link> sits in <head>.
Steps 5–6: the table uses table, table-bordered, table-striped, table-hover and table-dark. The table-responsive wrapper makes it scroll sideways on small screens.
Step 7: <header> and <footer> carry the title and copyright text.
OUTPUT

This is an approximate preview, since the real page loads Bootstrap's own styles.

For the OUTPUT section of your record, run python manage.py runserver and take a screenshot of the page at http://127.0.0.1:8000/. If you want to show the responsive layout, take a second screenshot with the browser window narrowed.

RESULT

A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
