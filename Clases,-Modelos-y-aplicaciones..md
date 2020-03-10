# Introducción a las clases, modelos y apliacaciones de Koover. (M.Alvez)

### Modelos

Antes de comenzar a escribir las clases que definen a nuestros modelos hay que instalar un complemento, su nombre es Pillow y sirve para crear scripts y ayudarnos a interactuar con la base de datos de una manera muy simple y rápida. 

Para instalar Pillow, luego de tener inicializado nuestro ambiente hay que tipear `pip install pillow` y presionar enter.
Una vez realizado este paso no nos debería otorgar ningún error, simplemente generar un salto de linea en la consola de comandos y en nuestra raíz del directorio nos aparecerá un nuevo archivo llamado models.py

¿Qué es un modelo?

**Un modelo es la única y definitiva fuente de datos de nuestra información. Contiene los campos y comportamientos esenciales de los datos que vamos a guardar.**

Ahora si tenemos todas las condiciones dadas como para poder empezar a crear una app y editar los modelos.
Que es una app, es una función especifica de nuestro sistema web que implica una coordinación de peticiones que interactuan entre los modelos y las vistas.

Entonces en este caso como ejemplo voy a crear una app noticias para crear un dashboard dinámico en el backend y poder editarlas desde allí demostrando los pasos que hay que realizar para poder de esta manera interactuar con la base de datos.

Lo que debo realizar entonces para poder crear la App Noticias es abrir la consola y escribir el siguiente código:

`python manage.py startapp Noticias` 

Una vez allí vamos a cargar los campos que vamos a editar en cada una de nuestras noticias y vamos a definir los campos y sus tipos y donde aplicaremos este código, en el archivo models.py de nuestra carpeta noticias.

Definimos los campos.

* El primero es el titulo al que lo llamaremos en su nombre en inglés title.
* El segundo campo es la descripción, lo llamaremos description.
* El tercer campo es la imagen de la portada de la noticias, la llamaremos image.
* El cuarto campo que es el que nos va a permitir realizar filtros por fecha, lo llamaremos created.
* El quinto campo es el campo que nos mostrara la fecha de la actualización, uploaded.

Estos campos representan las columnas en la base de datos y sus valores son los siguientes:

*     title = models.CharField(max_length=200) -> Esto es un campo de texto y se definen los caracteres permitidos.
*     description = models.TextField() -> Esto es un campo de area de texto > al texto.
*     image = models.ImageField() -> Esto es un formato de imagen.
*     created = models.TimeField(auto_now_add=True) -> Este es un campo de tipo fecha y hora que se crea de manera automática en el momento de la creación.
*     uploaded = models.TimeField(auto_now=True) -> Este es el campo de tipo fecha y hora que se modifica cuando se detectan cambios en la noticias.

[Documentación para ver los otros tipos de datos.](https://docs.djangoproject.com/en/2.0/ref/models/fields/#field-types)

Una vez establecido los modelos hay que cargar la aplicación Noticias en los settings.py

`INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'core',
    'noticias',
]`

Una vez realizado este procedimiento lo que realizaremos será la actualización de la migración para que se respalden los ficheros por si se produce algún error.

El comando a ejecutar es el siguiente: `python manage.py makemigrations noticias`
Si todo sale correcto, estamos en condiciones de producir la migración. Esto lo haremos con el siguiente código: `python manage.py migrate noticias`

Ahora se estaran preguntando para que hicimos todo esto, para poder comenzar de una vez por todas a registrar datos en nuestra base de datos. Como vamos a cargar los datos, lo vamos a realizar desde el dashboard propio de Django.
Pero de donde salio el dashboard, el dashboard se crea con la instalación de Django e ingresando a la ruta /admin accedemos a su interfaz de acceso.

Ahora como hacemos para poder entrar si nos pide un usuario y una contraseña que no tenemos ni idea cual es. Simple vamos a crear el superusuario administrador del dashboard.

Vamos a tipear en la consola: `python manage.py createsuperuser`
Allí designaremos el nombre del usuario

