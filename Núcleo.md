# STATIC
### Fichero de elementos estáticos 

Como sabrán hay varias cosas que no se podrían realizar si no se configura correctamente el servidor de prueba de Koover.

Una de estas configuraciones requiere la creación de la carpeta **STATIC** dentro del **CORE**.

Que por consiguiente, en base a la lógica programacional debería tener una nueva carpeta en su interior llamada **CORE**

Precisamente aquí en esta carpeta, es en donde colocaremos todos los ficheros que le dan sentido estructural, funcional y estético a nuestro sistema. Dentro de ella encontraremos a las carpetas JS, CSS, IMG, LIBS, entre otras.

En esta carpeta también se almacenaran todos nuestros templates, los cuales consumen los datos proporcionados por los archivos de estilos y funciones dinámicas de Javascript. 

A nivel de nuestros template, tendremos las plantillas modularizadas a las que llamaremos **Plantillas base**. Estas son  la plantilla.html, header-footer-log.html y header-footer-reg.html.

Para que estas plantillas base puedan consumir los recursos de la carpeta **Static**, tiene que llamar o cargar esta carpeta y para poder hacerlo utilizamos un bloque de Django. 

El bloque es el siguiente: 

`{% load static %}`

Que en definitiva lo que hace es cargar la ruta de la carpeta **Static**.

Llamando posteriormente a los enlaces de manera dinámica hacia nuestras plantillas base, utilizando el bloque:

`{% static '...url del archivo ...'%}`

# Vistas
### Archivo Views.py del Core

El núcleo del sistema almacena todos nuestros templates y los archivos que dan sentido a la estructura del sitio pero estos posteriormente tienen que estar enlazados en la carpeta principal del proyecto, en nuestro caso esta carpeta es `KOOVER`, siendo servidos o llamados por el archivo URLs.py.

Es por este motivo que desde nuestro archivo Views.py importamos shorecuts que luego declaramos, renderisamos y retornamos una vista, haciendo referencia a la url de la ubicación del archivo HTML.

Asimilando esta lógica, podemos entender el proceso de desarrollo utilizado en este proyecto. Donde de manera implícita utilizamos un Modelo, que importa un Controlador y sirve una Vista (MODELO, VISTA, CONTROLADOR). 