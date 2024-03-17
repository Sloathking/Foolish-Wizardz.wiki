# Bootstrap Cheatsheet
Author: Josh E
***
Django is just a giant CCS file with tons of pre-defined styles so that we don't have to create every style we want. To access a bootstrap class, make sure `django-bootstrapX` is installed and then use the `class="style here"` format. 
### django-bootstrap5 installation links
Resources:
[How to add and use Bootstrap5 in django](https://ngangasn.com/how-to-use-bootstrap-5-with-django-the-right-way/?expand_article=1)

[Installation - django-bootstrap5 23.4 documentation](https://django-bootstrap5.readthedocs.io/en/latest/installation.html)

In your virtual env run 
```BASH
pip install django-bootstrap5
```
Add "django_bootstrap5" to the list of installed apps
Then to load django into your project...

Include these lines of code in your base HTML template:

```HTML
{% load django_bootstrap5 %}
{% bootstrap_css %}
{% bootstrap_javascript %}
{% bootstrap_messages %}
```

You can now use bootstrap's styles in your project by assigning a class. For example creating a button with bootstrap styling:
```HTML
<a href="https://apple.com" class="btn btn-info">Apple</a>
```
Bootstrap has a plethora of button styles

![image](https://github.com/Sloathking/Foolish-Wizardz/assets/49260645/20cb901e-21a8-404e-98f5-ad67255825e7)

### Navbar
There is too much to put in this documentation, but see [this link](https://getbootstrap.com/docs/5.2/components/navbar/) for full documentation to implement a navbar.

### Containers
Use the .container class for a basic container. [Other container types](https://getbootstrap.com/docs/5.2/layout/containers/)
```HTML 
<div class="container"> 
  <!-- content here --> 
</div>
```
### Colors
Bootstrap defines many different colors for you to use: [Bootstrap colors](https://getbootstrap.com/docs/5.0/customize/color/)

### Accessibility
Bootstrap provides a way to hide content visually for screen readers to access. Use the ".visually-hidden" class to use this. 
```HTMl
<p class="text-danger">
  <span class="visually-hidden">Danger: </span>
  This action is not reversible
</p>
```
[Additional accessibility options](https://getbootstrap.com/docs/5.2/getting-started/accessibility/)

***
## Other bootstrap stuff
There are so many different styles with bootstrap and I can't include them all in this documentation. Check out [Getting started with Bootstrap](https://getbootstrap.com/docs/5.3/getting-started/introduction/) to find out more. 


