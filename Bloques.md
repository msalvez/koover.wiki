# Bloques y Extensiones
### Información sobre los bloques su uso y aplicación

Ahora lo que vamos a ver es la lógica de los bloques en python aplicado a Django, conocido como Herencia de plantillas.

Como ya sabrán en programación cuando estamos repitiendo el código algo estamos haciendo mal. Python nos permite dinamizar el contenido interactuando con la base de datos y las propias funciones del lenguaje.
Lo que nos permite mostrar cierta estructura aplicando ciclos, condiciones o declarando variables.
 
¿Cómo hemos estado utilizando esas ventajas que nos da Python y el Framework Django? 

Creando bloques y extendiendolos a todos los archivos específicos, dejandolos dinámicos y extendiendidos a lo largo de todas las plantillas que forman parte de las vistas de nuestra aplicación.

Para extender tenemos que utilizar el bloque extends llamandolo `{% extends 'core/plantilla.html' %}` y colocando el contenido dinámico de nuestras plantillas como la de la pagina de inicio dentro del bloque. 

`{% block content %} codigo html {% endblock %}`

Los únicos archivos templates html que son diferentes al resto de los archivo son el login y el registro.


**¿Que hemos dinamizado hasta ahora?**

***

Hemos creado dinamicamente el header, el footer y también los títulos de las paginas.

Creamos el bloque titulo = `**{% block title %}...{% endblock %}**` - Lo encontramos en el body del archivo template.

Creamos el bloque content = `**{% block content %}...{% endblock %}**` - Lo encontramos en el Head del archivo template.

Son llamados y extendidos a las plantillas.html de cada una de las paginas. 

Llamamos a las urls mediante `**{% url '...' %}**`

