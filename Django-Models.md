# Django Models
By Brett W

Django models determine what kind of data you are storing in the database, how that data is stored, and what kind of behavior to expect.
Django models are also just Python classes, that you define within the models.py file of your application.
Our Portfolio application will be composed of 3 primary models: Student, Portfolio, and Project.

## Student Model
This hold information on the students that have created accounts for the Portfolio application, and holds some basic information to identify which student it belongs to, and other information about their degree and major.

![Student-UML](https://github.com/Sloathking/Foolish-Wizardz/assets/58231522/020f162d-b339-4585-b927-0636ce91f584)

```python
class Student(models.Model):
    #List of choices for major value in database, human readable name
    MAJOR = (
        ('CSCI-BS', 'BS in Computer Science'),
        ('CPEN-BS', 'BS in Computer Engineering'),
        ('BIGD-BI', 'BI in Game Design and Development'),
        ('BICS-BI', 'BI in Computer Science'),
        ('BISC-BI', 'BI in Computer Security'),
        ('CSCI-BA', 'BA in Computer Science'),
        ('DASE-BS', 'BS in Data Analytics and Systems Engineering')
    )
    name = models.CharField(max_length=200)
    email = models.CharField("UCCS Email", max_length=200)
    major = models.CharField(max_length=200, choices=MAJOR)

    def __str__(self): return self.name
    
    def get_absolute_url(self): return reverse('student-detail', args=[str(self.id)])
```

## Portfolio Model
Each Student will have a Portfolio that is responsible for storing the projects that Students will be adding to the application.

![Portfolio-UML](https://github.com/Sloathking/Foolish-Wizardz/assets/58231522/b2d8aa9f-2c61-4964-8320-b968c41138db)

```python
class Portfolio(models.Model):
    title = models.CharField(max_length=200)
    contact_email = models.CharField("Contact Email", max_length=200)
    is_active = False
    about = models.TextField("About", blank=True)
    #student = models.OneToOneField(Student, on_delete=models.CASCADE, null=True)

    def __str__(self): return self.title
    
    def get_absolute_url(self): return reverse('portfolio-detail', args=[str(self.id)])
```

## Project Model


![Project-UML](https://github.com/Sloathking/Foolish-Wizardz/assets/58231522/307bbcb7-4c2d-4cc4-bab6-c7c43f34fa48)

```python
class Project(models.Model):
    title = models.CharField(max_length=200)
    description = models.TextField("Project Description")

    def __str__(self): return self.title
    
    def get_absolute_url(self): return reverse('project-detail', args=[str(self.id)])
```
