Welcome to the summerappchallenge wiki!

1. Create the project.


2. Create sub directories to the project.
`django-admin startapp home`


3. Run the project.
`python manage.py runserver`

4. Apply the database changes
`python manage.py migrate`

5. To create a super user with having all the credentials.
`python manage.py createsuperuser`

6. Using Django shell for creating and querying data
`python manage.py shell`

### Authentication
REST implementation of [Django](https://www.djangoproject.com/) authentication system. djoser library provides a set of [Django Rest Framework](http://www.django-rest-framework.org/) views to handle basic actions such as registration, login, logout, password reset and account activation. It works with [custom user model](https://docs.djangoproject.com/en/dev/topics/auth/customizing/).

Reference - https://djoser.readthedocs.io/en/latest/getting_started.html

http://localhost:8000/auth/users/



