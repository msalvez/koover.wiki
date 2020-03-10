# Introducción a las clases, modelos y apliacaciones de Koover. (M.Alvez)

### Modelos

Antes de comenzar a escribir las clases que definen a nuestros modelos hay que instalar un complemento, su nombre es Pillow y sirve para crear scripts y ayudarnos a interactuar con la base de datos de una manera muy simple y rápida. 

Para instalar Pillow, luego de tener inicializado nuestro ambiente hay que tipear `pip install pillow` y presionar enter.
Una vez realizado esto paso no nos debería otorgar ningún error simplemente generar un salto de linea en la consola de comandos y en nuestra raíz del directorio nos aparecera un nuevo archivo llamado models.py

¿Qué es un modelo?
**Un modelo es la única y definitiva fuente de datos de nuestra información. Contiene los campos y comportamientos esenciales de los datos que vamos a guardar.**

Ahora si tenemos todas las condiciones dadas como para poder empezar a crear una app y editar los modelos.
Que es una app, es una función especifica de nuestro sistema web que implica una coordinación de peticiones que interactuan entre los modelos y las vistas.

Entonces en este caso como ejemplo voy a crear una app noticias para crear un dashboard dinámico en el backend y poder editarlas desde allí demostrando los pasos que hay que realizar para poder de esta manera interactuar con la base de datos.

Lo que debo realizar entonces para poder crear la App Noticias es abrir la consola y escribir el siguiente código:

`python manage.py startapp Noticias` 

