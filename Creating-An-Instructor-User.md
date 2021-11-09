First, navigate to the CodeReview folder and open a new powershell window
  
Before running any statements below, make sure you've activated the virtual environment by running
```sh
.\venv\Scripts\activate.ps1
```  
This will ensure that you have access to the correct python environment with the `python` command.  
  
To create an account for the instructor to use, run
```sh
python manage.py createsuperuser
```
Django will now prompt you to create an account, enter the information it asks for
```sh
username: my-instructor-account
email: example@example.com
password: *********
confirm password: *********
```
You can now log in to the CodeReview site with these credentials.  