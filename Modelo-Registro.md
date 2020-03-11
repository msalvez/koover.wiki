* Se creó modelo Registro con python manage.py startapp Usuarios

* Se creó archivo llamado "formularios.py" generando clase FormularioDeRegistro tipo UserCreationForm con datos adicionales de Nombre y Apellido se le creó un id='registro', que mediante un method="POST" valida los datos del usuario y si no existe el usuario lo crea, si ya existe indica que el usuario ya existe.

* Se creó vista de registro(Formulario de registro), login, perfil y logout en views.py en Usuarios.

* Se actualizó la ubicación de login.html, registro.html y perfil-backend2.html, ahora se encuentran en usuarios/templates/usuarios.

* Se actualizaron templates con renderización de formularios mediante Django.

* Se creó nuevo campo "phone_number" varchar (9) en tabla de Users en la DB. 


