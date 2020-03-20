## Guía de instrucciones

Pasos a realizar: 

1- Descargar e instalar Anaconda ([Descargar Anaconda](https://www.anaconda.com/downloads)).

2- Abrir Anaconda Powershell Promp en nuestro computador.

3- En la consola, colocar el siguiente comando `conda create -n py36 python==3.6` 

4- Terminada la instalación del proceso ejecutado en el punto 3 tendremos que ejecutar el siguiente comando `activate py36`, para poder de esta manera iniciar el ambiente de prueba.

5- Cuando el Ambiente se haya inicializado instalaremos Django 2.0.2 a través de pip ejecutando el siguiente comando `pip install django==2.0.2`

6- Ahora crearemos el proyecto Koover con Django y para ello tendremos que ejecutar en la consola el comando `django-admin startproject Koover`.
****Recordar que se recomienda instalar el proyecto en una ruta de fácil acceso. Ej: C://mipc/desktop****

7- Nos dirigimos a la carpeta user en nuestro pc buscamos a nuestro usuario ejempo MathiasPC y alli buscamos nuestro proyecto koover el cual al iniciarse contiene las siguientes carpetas:

/manage.py

../koover/

../koover/init.py

../koover/settings.py

../koover/urls.py

../koover/wsgi.py

8- Ahora podemos abrir nuestro editor de codigo de preferencia. (Recomendamos usar Visual estudio code ya que detecta el ambiente de desarrollo automaticamente, lo vemos en el borde inferior izquierdo del editor tenemos que abrir el archivo manage.py (Demora un poco en cargar el ambiente pero tendria que cargarles algo como esto "Python 3.7.6 (conda)"), cuando les aparezca el ambiente le vamos a dar click y en el buscador vamos a colocar py36 y le vamos a dar click. Se va a recargar la pagina y luego vamos a abrir la terminal.)

El resultado de este punto es:

Microsoft Windows [Versión 6.3.9600] (c) 2013 Microsoft Corporation. Todos los derechos reservados.

C:\curso-python\koover>C:\ProgramData\Miniconda3\Scripts\activate C:\Users\MathiasPC\Anaconda3\envs\py36

(py36) C:\curso-python\koover>

9- Vamos a instalar un par de complementos uno de ellos sera el resaltador de codigo pylint

En la consola ya posicionados en nuestro ambiente vamos a colocar el siguiente comando:

conda install pylint

Presionamos enter y dejamos que la magia suceda. Luego le decimos que procesa presionando la tecla Y.