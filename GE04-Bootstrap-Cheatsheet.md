# Bootstrap Cheatsheet
Author: Josh E
***
### django-bootstrap5 installation links

[How to add and use Bootstrap5 in django](https://ngangasn.com/how-to-use-bootstrap-5-with-django-the-right-way/?expand_article=1)

[Installation - django-bootstrap5 23.4 documentation](https://django-bootstrap5.readthedocs.io/en/latest/installation.html)
***

### To activate django in project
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



