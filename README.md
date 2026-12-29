
# EX.No: 03 DEVELOP A DJANGO-BASED CRUD APPLICATION
## Date:26-12-2026
## AIM

To develop a Django-based web application that performs CRUD (Create, Read, Update, and Delete) operations on student records.

## ALGORITHM

1. Create a Django project and an application.
2. Define the `Student` model with the required fields (Name and Email).
3. Run migrations to create the database table.
4. Configure URL routing for Home, Add, Update, and Delete operations.
5. Create the `home()` view to retrieve and display all student records.
6. Create the `add()` view to insert a new student record into the database.
7. Create the `update()` view to modify an existing student record using its ID.
8. Create the `delete()` view to remove a student record using its ID.
9. Design the HTML page with separate forms/buttons for Add, View, Update, and Delete operations.
10. Run the Django development server and perform all CRUD operations through the web browser.

## PROGRAM

            === students/models.py ===
      from django.db import models
      
      class Student(models.Model):
          name = models.CharField(max_length=100)
          email = models.EmailField(unique=True)
      
          def __str__(self):
              return self.name
      
      
      === students/views.py ===
      from django.shortcuts import render, redirect, get_object_or_404
      from .models import Student
      
      # Read - Display all student records
      def home(request):
          students = Student.objects.all()
          return render(request, 'home.html', {'students': students})
      
      # Create - Add a new student record
      def add(request):
          if request.method == 'POST':
              name = request.POST.get('name')
              email = request.POST.get('email')
              if name and email:
                  Student.objects.create(name=name, email=email)
          return redirect('home')
      
      # Update - Modify an existing student record by ID
      def update(request, id):
          student = get_object_or_404(Student, id=id)
          if request.method == 'POST':
              student.name = request.POST.get('name')
              student.email = request.POST.get('email')
              student.save()
              return redirect('home')
          return render(request, 'home.html', {
              'students': Student.objects.all(),
              'edit_student': student
          })
      
      # Delete - Remove a student record by ID
      def delete(request, id):
          student = get_object_or_404(Student, id=id)
          student.delete()
          return redirect('home')
      
      
      === students/urls.py ===
      from django.urls import path
      from . import views
      
      urlpatterns = [
          path('', views.home, name='home'),
          path('add/', views.add, name='add'),
          path('update/<int:id>/', views.update, name='update'),
          path('delete/<int:id>/', views.delete, name='delete'),
      ]
      
      
      === student_crud/urls.py ===
      from django.contrib import admin
      from django.urls import path, include
      
      urlpatterns = [
          path('admin/', admin.site.urls),
          path('', include('students.urls')),
      ]
      
      
      === students/templates/home.html ===
      <!DOCTYPE html>
      <html lang="en">
      <head>
          <meta charset="UTF-8">
          <meta name="viewport" content="width=device-width, initial-scale=1.0">
          <title>Django Student CRUD</title>
          <style>
              * {
                  box-sizing: border-box;
                  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
              }
              body {
                  background-color: #f1f5f9;
                  margin: 0;
                  padding: 30px;
                  color: #1e293b;
              }
              .container {
                  max-width: 800px;
                  margin: 0 auto;
                  background: #ffffff;
                  padding: 25px 30px;
                  border-radius: 10px;
                  box-shadow: 0 4px
      


## OUTPUT
<img width="657" height="412" alt="image" src="https://github.com/user-attachments/assets/25c335bd-d8da-4711-9afd-2448dd296df8" />



## RESULT

A Django-based CRUD web application was successfully developed to perform Create, Read, Update, and Delete operations on student records using SQLite as the backend database.
