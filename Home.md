Welcome to the Studio-Manager wiki!
Project and issues have been made as well as the ERD located here:
[ERD](https://www.lucidchart.com/documents/edit/7a0e7119-6e77-47dd-bb9d-a08045dcf42d/0)
I will be using a restful api along with built in auth capabilities the django offers

# Steps for Django Rest
1. create class that is model of data in models.py
1. create a serializer that uses that model and displays its fields in serializers.py
1. in views.py create view using model and serializer
1. in urls.py register the view in a url
