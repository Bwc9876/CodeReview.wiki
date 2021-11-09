In the event that an instructor has lost their password, navigate to the CodeReview folder and open a new powershell window  
  
Before running any statements below, make sure you've activated the virtual environment by running
```sh
.\venv\Scripts\activate.ps1
```  
This will ensure that you have access to the correct python environment with the `python` command.  
  
Then, run the following, replacing "my-instructor" with the instructor's username
```sh
python manage.py changepassword my-instructor
```
Then, follow the interactive prompt to change the password. 
```sh
new password: ***********
confirm new password: ***********
```
The instructor can now use the new password to log in.  
Note changing non-instructor passwords has to be done through ActiveDirectory.

 