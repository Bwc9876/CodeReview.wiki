# THIS PAGE IS A WORK IN PROGRESS
## Preface
This is a pretty long process and easy to mess up, so make sure you know how to use IIS and python beforehand
## Dependencies
You'll need to install the following:
- Git: To download the app
- Python 3.9: To run the app
- MySQL Server: To act as the database
- IIS: To host the site
- ActiveDirectory (can be on a different server): To authenticate with
## Setting up the project folder
First and foremost, you need to download the code, navigate to the folder where you want the code to be downloaded and run the following:
```sh
git clone https://github.com/Bwc9876/CodeReview.git
cd CodeReview
```
This will download the app.  
Next up, you'll want to create a python virtual environment to run the app in, you can do this by running the following:
```sh
python -m venv venv
```
This will create a new folder named "venv" in the app directory.  
Now that we made the virtual environment, we need to activate it, this is done by running:
```sh
./venv/Scripts/activate.ps1
```
Now you should see (venv) in the current line, this indicated the environment was activated successfully.  
Now we need to install dependencies, this is done by running:
```sh
pip install -r requirements.txt
```
In addition, run the following to install wfastcgi, which we use to host the app on IIS
```sh
pip install wfastcgi
```
Now we have our dependencies installed.  
## Setting up the environment
Now we'll need to setup environment variables, look at the [environment variables](https://github.com/Bwc9876/CodeReview#environment-variables) section of the README for more info on what each one does.  
Now, create a new file in the CodeReview folder named "env.ps1".  
Fill it out in this format, replacing "KEY" with the environment variable's name and VALUE with it's value.  
```ps
$Env:KEY=VALUE
```
Make a new line for each environment variable.  
We have now set up our environment variables.  
## Database
Next up, we'll set up our database, start off by opening a new powershell window and navigating to the CodeReview folder and executing the following.
```sh
./venv/Scripts/activate.ps1
./env.ps1
```
Now, run the following to set up the database.  
```sh
python manage.py migrate
```
This will create the necessary tables for the app.  
## Static files
Before closing the powershell window from the database section, run the following to copy static files to the proper folder.  
```sh
python manage.py collectstatic
```
Say yes to any warnings about overriding old files.  
We've now set up our static files. 
## wfastcgi
Next up, you'll need to open an **administrator** powershell window in the CodeReview folder.  
```sh
python ./venv/Scripts/wfastcgi-enable.py
```
This will output a string that looks like this:
```
C:/path/to/CodeReview/venv/bin/python.exe|C:/path/to/CodeReview/venv/lib/site-pacakages/wfastcgi.py
```
Note that if you need quotes (either of the paths have spaces), you'll need to replace them with the xml quote escape: `&quot;`.  
 
