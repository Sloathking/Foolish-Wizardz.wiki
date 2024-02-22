# Technical Documentation

**Authors:** Joshua E, Ryan M, Brett W, Mattie

## Table of Contents

- [Quick Commands](#quick-commands)
- [Virtual Env Setup](#virtual-env-setup)
- [Manage project in VS Code](#manage-project-in-vs-code)
- [Git & GitHub setup](#git--github-setup)
- [Creating a GitHub repo on the website](#creating-a-github-repo-on-the-website)
- [Add a .gitignore file to the new repo](#add-a-gitignore-file-to-the-new-repo)
- [Portfolio App Initialization](#portfolio-app-initialization)
- [URI paths and routing](#uri-paths-and-routing)
- [HTML Template](#html-template)
- [Version on the sprint01 branch](#version-on-the-sprint01-branch)
- [Adding static files](#adding-static-files)
- [Version Tagging](#version-tagging)
- [GE03 Documentation](#ge03-documentation)

## Quick Commands

- Virtual Env Setup
- Manage project in VS Code
- Git & GitHub setup
- Creating a GitHub repo on the website
- Add a .gitignore file to the new repo
- Portfolio App Initialization
- URI paths and routing
- HTML Template
- Version on the sprint01 branch
- Adding static files
- Version Tagging
- Set up Database and Migrations
- Create SuperUser and Login to Admin Panel
- Create Student Model
- Models and Relationships

## Virtual Env Setup

Instructions for creating and activating virtual environment.
Installation of Django with specific version.
Setting up directory structure.
<details>
  <summary>See More</summary>
  # Virtual env setup  
 Virtual env's are used for isolation and portability of your code. Attempting to contain all dependencies in their own little bubble. This does not always work in practice and a docker container is preferable, but with that slight note aside, the setup is simple.  <br>
1) ```py -3 -m venv djvenv```  <br>
2) ```source djvenv/Scripts/activate```  (or for unix ```source djvenv/bin/activate```)   <br>
That's it. now the venv container is setup and you can work with it. Run deactivate to get out of it. Any packages installed via pip will go into this subdomain of python that you have created.  <br>
</details>

## Manage project in VS Code

Opening project in VS Code.
Setting default terminal.
Managing project files.

## Git & GitHub setup

Initialization of local repository.
Linking to remote GitHub repo.
Pushing local changes to GitHub.
See [Github Setup](https://github.com/Sloathking/Foolish-Wizardz/wiki/Git-&-Github-Setup)

```bash
git checkout 'sprint01'
git add .
git commit -m 'commit message'
git push -set-upstream origin sprint01
```

## Creating a GitHub repo on the website

Creating a new GitHub repository.
Linking local repo to remote GitHub repo.
Pushing local changes to remote repo.

## Add a .gitignore file to the new repo

Creating and formatting .gitignore file.
Specifying files and directories to ignore.

## Portfolio App Initialization

Initializing Django project.
Handling URI paths and routing.

## HTML Template

Creating HTML templates for portfolio app.
Adding necessary links for proper functioning.

## Version on the sprint01 branch

Committing and pushing changes to sprint01 branch.

## Adding static files

Setting up directory for static files.
Configuring settings for Django to find static files.
Updating HTML template to include static files.

## Version Tagging

Tagging current branch.
Pushing tags to remote repository.

## GE03 Documentation

Setting up Database and Migrations.
Creating SuperUser and accessing Admin Panel.
Creating Student Model and defining Relationships.
