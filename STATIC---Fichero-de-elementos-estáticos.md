# STATIC
### Fichero de elementos estáticos 

Como sabrán hay varias cosas que no se podrían realizar si no se configura correctamente el servidor de prueba de Koover.
Una de estas configuraciones requiere la creación de la carpeta **STATIC** dentro del **CORE**.

Que por consiguiente, en base a la lógica programacional debería tener una nueva carpeta en su interior llamada **CORE**

Precisamente aquí en esta carpeta, es donde colocaremos todos los ficheros que le dan sentido estructural, funcional y estético a nuestro sistema. Dentro de ellos los JS, CSS, Bootstrap, entre otros.

A nivel de nuestras plantillas de base plantilla.html, header-footer-log.html y header-footer-reg.html tendremos que cargar la dirección de la carpeta Static y esto lo realizamos con un bloque. 

El bloque es el siguiente: 
`{% upload static %}`
Que en definitiva lo que hace es cargar la ruta de la carpeta **static**.

Llamando posterior mente a los enlaces de manera dinámica dentro de nuestras plantillas base y esto lo realizamos con el siguiente bloque:
`{% static '...url del archivo ...'%}`