To update the website, you'll first want to stop the site in IIS.  
![Stop IIS](https://github.com/Bwc9876/CodeReview/blob/11c90a4de9a7948c61d13054638cc3a626e02d1c/concept/Wiki%20Images/IIS-Stop.png)
Next, you'll want to pull from the GitHub repository where updates have taken place.  
Navigate to the CodeReview directory and open a new powershell window.  
```sh
git init
git pull
```
This will pull changes off of GitHub.  
Before running any statements below, make sure you've activated the virtual environment by running
```sh
.\venv\Scripts\activate.ps1
.\env.ps1
```  
This will ensure that you have access to the correct python environment with the `python` command.  
  
Next, you'll need to apply any changes in the database by running  
```sh
python manage.py migrate
```  
Then, update any static files
```sh
python manage.py collectstatic
```
(say yes to any warnings about overriding old files.)  
  
Optionally, you can run tests to ensure everything works correctly  
```sh
python run_tests.py
```
Finally, start your IIS site again  
![Start IIS](https://github.com/Bwc9876/CodeReview/blob/11c90a4de9a7948c61d13054638cc3a626e02d1c/concept/Wiki%20Images/IIS-Start.png)