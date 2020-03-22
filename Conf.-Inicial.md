*****************************************************
### Comenzando a entender la cosa ###
*****************************************************
Una vez configurado el ambiente y entendiendo un poco más de que va la cosa, vamos a ver unos elementos importantes.
El primero de ellos es el Manage.py que contiene todos los comandos a ejecutar.

**(Para poder hacerlo desde visual Studio Code, vamos a pararnos arriba del archivo y con el botón derecho vamos a presionar run python file in terminal)**

Este script contiene escondidos muchos comandos importantes que al realizar esta acción nos empieza a revelar un poco mas la cosa. 

Uno de los comandos importantes es runserver, el cual inicia el servidor de despliegue de Django.

Ahora como desplegamos el servidor en nuestro entorno de desarrollo. 
Es algo simple, lo que vamos a hacer es ejecutar en la consola de comandos de Visual Studio Code el comando  ***`python manage.py runserver`**** presionamos enter y se debe desplegar el servidor:

`System check identified no issues (0 silenced).`

`March 22, 2020 - 20:17:12`

`Django version 3.0.4, using settings 'koover.settings'`

`Starting development server at http://127.0.0.1:8000/`

`Quit the server with CTRL-BREAK.`


Por si no se dieron cuenta el localhost, servidor local se abre con la siguiente dirección: http://127.0.0.1:8000/
Podemos copiar la dirección o simplemente en la terminar apretar alt+click y nos abre el enlace en nuestro navegador de preferencia.

Cuando abrimos el servidor local vemos la bienvenida de Django a nuestro proyecto y también vemos que nos muestra que desde nuestro archivo settings esta activado el MODE DEBUG, que es correcto ya que lo desactivaríamos únicamente en el modo de producción. Es decir cuando este funcional o en linea nuestra aplicación.

El archivo de la instalación inicial esta en inglés, pero el idioma se puede modificar en la página settings. Modificando el "lenguaje_code='en-us'" por "LANGUAGE_CODE = 'es'"

Ahora volviendo a lo importante nosotros dijimos que íbamos a usar mysql como gestor de base de datos pero django trae por defecto a sqlite3 (son similares así que vamos a utilizar esta base de datos por defecto).

¿Que tenemos que hacer ahora para poder configurar la base de datos?
Luego de la instalación veremos una alerta de Django que nos indicara lo siguiente:

"You have 14 unapplied migration(s). Your project may not work properly until you apply the migrations for app(s): admin, auth, contenttypes, sessions.
Run 'python manage.py migrate' to apply them." Enconces bueno hay que aplicar esa configuración.

Por lo que tendremos que pausar el servidor presionando control+c y luego aplicamos el comando `***python manage.py migrate***` presionamos enter y dejamos que la magia suceda.

OK, todo muy lindo pero ¿Por qué elegimos DJango?
Porque Django va a instalar unas APPS que nos permiten optimizar y reutilizar código de una manera asombrosa.

Donde vemos estas apps que instalamos, las vamos a ver luego de ejecutar el comando manage.py migrate en el archivo settings.py en el diccionario creado llamado 

**INSTALLED_APPS = [

    'django.contrib.admin',

    'django.contrib.auth',

    'django.contrib.contenttypes',

    'django.contrib.sessions',

    'django.contrib.messages',

    'django.contrib.staticfiles',

]**

Acá es donde vamos a modularizar las apps que vamos a ir creando es decir las funciones que las podemos ir reutilizando! 

Entonces que vamos hacer ahora el núcleo de nuestra aplicación, el core.

Para poder hacerlo vamos a ir a nuestra consola y vamos a escribir python manage.py startapp core 
Luego de realizado esto es que se crea la carpeta **CORE**.

El core tiene nuevos ficheros que se corresponden a la librería de las apps, pero de estos ficheros el mas importante es el views.py que es el que voy a empezar a utilizar.
Lo voy a empezar a utilizar porque es acá donde se definen las vistas de la app.

Lo primero que cree fue el importador del HttpResponse, voy a empezar a crear las vistas y luego desde el archivo urls.py y voy a importar las vistas. 

¿Como importo las vistas? lo realizo colocando el siguiente codigo: `from core import views` (Es decir realizo la importación).

Luego coloco el path que se coloca dentro desde las URLPATTERS, llamando al parche (path). `path('', views.home, name="home")`

Esta vista creada de ejemplo es el HOME el nuevo INICIO.

Conociendo a donde tenemos que empezar a realizar los cambios lo que vamos a comenzar a hacer es a intervenir el CORE para que de esta manera podamos ejecutar cada una de nuestras vistas es decir nuestros archivos HTML creados anteriormente. 
Para eso tomo a Koover.uy/beta como punto de referencia funcional y empiezo a llamar a los archivos

Index.html ahora Inicio.html
Login.html 
Registro.html
Nosotros.html

y de esta manera lo hacemos con todos los archivos restantes.

Conociendo todas estas configuraciones estamos en condiciones de continuar comprendiendo nuestra aplicación.