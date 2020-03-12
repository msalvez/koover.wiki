## Inicio del módulo

* Se creó modelo Usuarios con python manage.py startapp Usuarios

* Se creó archivo llamado "formularios.py" generando clase FormularioDeRegistro tipo UserCreationForm con datos adicionales de Nombre y Apellido se le creó un id='registro' siguiendo formas explicadas en [tutorial](https://simpleisbetterthancomplex.com/tutorial/2017/02/18/how-to-create-user-sign-up-view.html), que mediante un method="POST" valida los datos del usuario y si no existe el usuario lo crea, si ya existe indica que el usuario ya existe.

* Se creó vista de registro(Formulario de registro), login, perfil y logout en views.py en Usuarios.

1. En views.py para registro se definió un método POST inherente a la clase FormularioDeRegistro creada en formularios.py. Con ayuda del tutorial de [Stack Overflow](https://stackoverflow.com/questions/13202845/removing-help-text-from-django-usercreateform) se quitaron textos de ayuda de los campos. Esto se definió en el archivo formularios.py

2. En views.py para login se definió un método POST en base al tutorial de [Hektor Profe](https://www.hektorprofe.net/tutorial/django-sistema-registro-login-logout)

3. En views.py para logout se creó un request de logout según tutorial de [Hektor Profe](https://www.hektorprofe.net/tutorial/django-sistema-registro-login-logout)

4. En views.py para perfil se creó el path


* Se actualizó la ubicación de login.html, registro.html y perfil-backend2.html, ahora se encuentran en usuarios/templates/usuarios.

* Se actualizaron templates con renderización de formularios mediante Django.

     {{ form.as_p }}
     {% csrf_token %}
    

* Se modificó el archivo urls.py

1. from usuarios import views as usuarios_views para traer el archivo views.py creado en Módulo Usuarios

2. path('login/', usuarios_views.login, name="login") para configurar el path de la vista login que se creó en views.py

3. path('perfil/', usuarios_views.perfil, name="perfil") para configurar el path de la vista perfil que se creó en views.py

4. path('registro/', usuarios_views.registro, name="registro") para configurar el path de la vista registro que se creó en views.py

* Se añadió nuevo campo "phone_number" Varchar (9)NN en tabla de Users en la DB utilizando DB Browser SQL, auth user>Modificar tabla> Añadir campo.


Glosario:
* Modelos: son las apps (core, noticias, usuarios, y otras a desarrollar)
* Vista(views): es a donde nos lleva la app con sus funciones
* Templates: es lo que la app nos va a mostrar

## Correcciones 11/3

* Se modificó la clase FormularioDeRegistro en formularios.py 
1. Se definió clean_email con condicionante de que si email ya está registrado no se crea nuevo usuario sino que avisa que el usuario con ese email ya existe.
2. Se editaron labels de first_name, last_name y email para que su label quede en español.





