# Object/Model-based Permissions
#### Author: Joshua Edwards 
***
NOTE: My documentation and implementation is a bit lacking because I have not fully figured out how I am implementing this object-based permission system into my app. I am trying to use a combination of role-based, decorators, and object-based to make it so I can decorate a function that I only want a specific user to access. I will update the team discord as I find out more information. 
•	Description of your technical task
Implement permissions with Django model/object relationships. 
•	A summary of what you have learned so far 
This type of permission system is most useful when you have your model relationships set up in a way where one model “owns” models or “has” other models related to them. For example, having a “Student” model that owns a “Portfolio” model that has “Project” models. When the relationships are set up in this way, the permissions can be used to only allow changes or viewing if the base model (Student) “owns” the model being viewed. It seems pretty simple and you can check ownership using a simple if statement to see if the student associated with the project is equal to the current student who is logged in. The logic gets a little tricky when figuring out where exactly is the best spot to check the association of the student to the project, and I am still working on figuring it out. 

•	Resources you used so far
[Managing User Permissions Django](https://www.linkedin.com/pulse/managing-user-permissions-django-best-practices-rashid-mahmood/)
[Custom Permissions in Django](https://retool.com/blog/how-to-manage-user-permissions-in-django)
[Conversation with ChatGPT about implementing object-based perms](https://chat.openai.com/share/51a4f20b-b109-43e8-bc49-6e1a1aa79d93)

•	Technical documentation you have so far
Python Decorators: [Great video on Python Decorators (15m)](https://www.youtube.com/watch?v=r7Dtus7N4pI) and this [1m Decorators vid](https://www.youtube.com/watch?v=BE-L7xu8pO4)
To use object-based permissions, your models must be set up so you have internal relationships between them both. You need to be able to get the related student from the profile model or the related profile from the student model. I have the Artist class to contain a OneToOne relation to the user who contains the login info. This way, I can verify the current logged in user against the user in the Artist they are trying to access to verify perms. 
 
 
My technical documentation is a little lacking because I haven’t fully figured out how I am actually implementing this object-based permissions system into my app. Will update in the discord as I get more info and progress. 

•	A screenshot of code you have implemented so far
In my “Artist” class (comparable to a student class):
 
Checking if the artist has a certain permission before allowing the user to view their page:
 
I am experimenting with using a combination of decorators and object/model relationships to handle permissions. Here is a decorator I’ve made that may work to function as an object permission check:
 
So I would decorate any function that I only want the owner of said model to be able to access. For instance, I could decorate the `editProfile()` function with `@user_is_owner` which would hopefully only allow the user to edit the profile if they are the owner of said profile.