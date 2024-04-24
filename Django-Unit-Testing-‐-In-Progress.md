# Unit Testing in Django
Author: Brett W.
***
## Overview
Automating the tests that will be used to test the functionality of our code, not only speeds up testing but also allows for early warnings if new additions will mess up something.

Django makes use of the Python standard library module `unittest` and follows a naming pattern of `test_*`.

## Steps
1. Setup folder and file structure
2. Write Tests

### Setup folder and file structure
>Create a `/test/` folder in the base directory.

![image](https://github.com/Sloathking/Foolish-Wizardz/assets/58231522/1594e2ef-96e7-4d52-a81a-aa4528057f91)

>Create an `__init__.py` file, and leave this file empty.

![image](https://github.com/Sloathking/Foolish-Wizardz/assets/58231522/0fdd6c3d-2c68-42fb-8698-4b1bf2cb15f1)

>Then create `test_*.py` files for the parts you want to test.

**DO NOT CREATE A `__pycache__` FOLDER. It will be created automatically when your run tests**