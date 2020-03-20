## Guía de instrucciones

Pasos a realizar: 

1- Descargar e instalar Anaconda ([Descargar Anaconda](https://www.anaconda.com/downloads)).

2- Abrir Anaconda Powershell Promp en nuestro computador.

3- En la consola, colocar el siguiente comando `conda create -n py36 python==3.6` 

4- Terminada la instalación del proceso ejecutado en el punto 3 tendremos que ejecutar el siguiente comando `activate py36`, para poder de ésta manera, iniciar el ambiente de prueba.

5- Cuando el Ambiente se haya inicializado instalaremos Django 2.0.2 a través de pip ejecutando el siguiente comando `pip install django==2.0.2`

6- Ahora crearemos el proyecto Koover con Django y para ello tendremos que ejecutar en la consola el comando `django-admin startproject Koover`.
****Recordar que se recomienda instalar el proyecto en una ruta de fácil acceso. Ej: C://mipc/desktop****

7- Una vez finalizada la instalación de nuestro proyecto tendremos las carpetas y archivos de la instalación base del proyecto de Django.

/manage.py

../koover/

../koover/init.py

../koover/settings.py

../koover/urls.py

../koover/wsgi.py

8- Ahora podremos abrir nuestro editor de código de preferencia y ejecutar el servidor. 
_(Recomendamos usar Visual Studio Code ya que detecta el ambiente de desarrollo automáticamente, lo vemos en el borde inferior izquierdo del editor tenemos que abrir el archivo manage.py ("Python 3.7.6 (conda)")._