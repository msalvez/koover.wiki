# Bloques y Extensiones
### Información sobre los bloques su uso y aplicación

Ahora lo que vamos a ver es la lógica de los bloques en python aplicado a Django.
En nuestro proyecto el mismo es creado en la carpeta core/templates y es llamado por el HTML plantilla.
 
Como lo hemos estado utilizando, creando bloques y extendiendolos en los archivos que quisimos dejar dinamicos.

**¿Que hemos dinamizado hasta ahora?**

***

Hemos creado dinamicamente el header y el footer y también los títulos de las paginas.

Creamos el bloque titulo = {% block title %}...{% endblock %} 
Creamos el bloque content = {% block content %}...{% endblock %}