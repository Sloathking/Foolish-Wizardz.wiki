# Listing Students
To list students with active portfolios, the following lines may be used in the index function in views.py:
![image](https://github.com/Sloathking/Foolish-Wizardz/assets/122593115/b2500fda-c956-4b8b-8370-f85dcf87ae05)

What this is doing is
1) Getting all student objects whose associated portfolio object that is active
2) Printing "active portfolio query set" followed by the QuerySet which is a list of all the acquired student objects
3) Rendering the index.html page and passing the QuerySet as an object called student_active_portfolios which can be referenced in the HTML file with Django syntax

In the template, listing the students will now be simple as creating a for-each loop, as in the below code snippet:
![image](https://github.com/Sloathking/Foolish-Wizardz/assets/122593115/5dde3469-3918-433c-8f09-c6776b49642c)
Basically, Django is iterating through student_active_portfolios and printing the necessary information from each portfolio.