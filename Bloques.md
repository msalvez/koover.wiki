# Bloques y Extensiones
### Información sobre los bloques su uso y aplicación

Ahora lo que vamos a ver es la lógica de los bloques en python aplicado a Django.
En nuestro proyecto el mismo es creado en la carpeta core/templates y es llamado por el HTML plantilla.
 
Como lo hemos estado utilizando, creando bloques y extendiendolos en los archivos que quisimos dejar dinamicos.

**¿Que hemos dinamizado hasta ahora?**

***

Hemos creado dinamicamente el header y el footer y también los títulos de las paginas.

Creamos el bloque titulo = {% block title %}...{% endblock %} - Lo encontramos en el body del archivo template.

Creamos el bloque content = {% block content %}...{% endblock %} - Lo encontramos en el Head del archivo template.

Son llamados y extendidos a las plantillas .html de cada una de las paginas. 

Sin dudas el otro bloque creado importante es el de las urls el cual es llamado mediante {% url '...' %}

