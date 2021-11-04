In the event that an instructor has lost their password, navigate to the CodeReview folder and open a new powershell window  
```sh
python manage.py changepassword {instructor's username}
```
Then, follow the interactive prompt to change the password. 
```sh
new password: ***********
confirm new password: ***********
```
The instructor can now use the new password to log in.  
Note changing non-instructor passwords has to be done through ActiveDirectory.

 