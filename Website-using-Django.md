Open PyCharm. If you have Pycharm Professional, then ``` File --> New Project --> Django```. If you have Pycharm Community, then follow these steps
*``` File --> New Project --> DjangoProject ``` where DjangoProject is the folder where you want to create it

Use a virtual environment and install Django in it

* Test if Django is installed by creating a  new python file and ```import django ```   ```print(django.get_version()) ```

* Open the terminal and cd to DjangoProject and enter

``` django-admin startproject mysiteName ``` 


* Run Server

``` cd mysiteName ```
``` python manage.py runserver ```

You are able to start Django server at http://127.0.0.1:8000/

* Create the application

``` cd mysiteName ``` 
``` python manage.py startapp webappName ```



