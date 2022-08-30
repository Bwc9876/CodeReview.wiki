The ActiveDirectory schema should be structured with two organizational units,  
AM for AM students  
PM for PM students  
Any users not in these organizational units but still found with BASE_CONTEXT will be an instructor.
Also, this system will expect a property called `mail` on users that contain the user's email address.  