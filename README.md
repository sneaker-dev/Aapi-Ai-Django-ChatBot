# Aapi (Artificial Intelligence ChatBot)

# Technologies Used:
- Python3
- Django Framework
- Tensorflow
- NLTK
- Numpy
- HTML, CSS
- JavaScript

# How to run ChatBot on your computer 🤔

- Install the required packages.
```
pip install -r requirements.txt
```
- First create `secret key` for project
- Requirements for creating new key:
	- Be a minimum of 50 characters in length
	- Contain a minimum of 5 unique characters
	- Not be prefixed with "django-insecure-"

- Now open project directory `/Aapi-Ai-Django-ChatBot/project/` where `settings.py` is located.
- Create new `.env` file and add the newly generated `secret key`
- .env file should look like this:
```
SECRET_KEY = "dlm*zt#1-3g!xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
```
- Save the .env file
- Do the migrations 
```
python manage.py migrate
```
- And run the project.
```
python manage.py runserver
```
***

