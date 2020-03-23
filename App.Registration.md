# App de registro
Aplicación para registrar, logrear y desloguear Usuarios.
## Ex-App Usuarios
Sustituimos la base inicial de usuarios y creamos la app Registration.
*******************

Esta app es creada para optimizar el código, remplazar clases y ampliar la expansión del código en base a vistas basadas en clases.

Esto utilizando de modelo a la documentación de Django que ya crea y utiliza sus propias vistas para desarrollar estos eventos como el login, password_change, registration, password_reset y profile. 

Koover en su archivo settings, posee una variable llamada **LOGIN_REDIRECT_URL** que al detectar el inicio de sesión redirige al usuario logeado a la pagina de aterrizaje interna de la aplicación en nuestro caso "categorías", como también hemos declarado la variable **LOGOUT_REDIRECT_URL** que finaliza la sesión destruyéndola y enviando al usuario al "inicio".

Registration importa desde las vistas a varios elementos como el **UserCreationFormWithEmail, ProfileForm, EmailForms**, que trae también a las vistas de creación y actualización. 
Utilizamos métodos de decoración que cumplen funciones importantes en las vistas de actualización del perfil del usuario y la actualización del email. 

También utilizamos el reverse_lazy que nos permite a través del método GET en la plantilla del login, saber si el usuario fue correctamente registrado y redirigir al mismo a la vista login una vez que se captura la variable de la url **REGISTER**.


## Las URLs
En registration, hemos creado el archivo URLS.py para poder agrupar en toda la app sus vistas, centralizando aquí todos los archivos que corresponden al login y al registro del usuario.

## Modelo
En el archivo donde establecemos los modelos, creamos la clase Profile donde se establecen todos los datos solicitados a los usuarios que serán almacenados y validados en la base de datos.

Como también utilizamos señales para optimizar el funcionamiento de nuestra app, evitando que se creen usuarios sin perfiles ya que si esto ocurriera produciría una falla fatal en nuestra aplicación.

También utilizamos una clase para optimizar las imágenes de los perfiles, creando una variable que almacena únicamente una foto por perfil borrando de manera definitiva las fotos anteriores. Permitiéndonos de esta manera optimizar espació en nuestra carpeta media.


## Formulario Forms.py
Aquí encontraremos el formulario para la creación del usuario que se basa en la importación de una función de Django que valida y genera formularios para este tipo de app (Login, Registro).

También al formulario de registro le aplicamos una validación que nos determina si el email ya se encuentra registrado  como también si la contraseña cumple los requisitos de validación e imprimimos los textos de ayuda.

## Los templates
Siguiendo la lógica de Django tendremos la carpeta registratión que posee todas las plantillas para imprimir las vistas funcionales de cada una de las clases creadas en esta aplicación.

Allí encontraremos a:

`Login.html`

`Registro.html`

`profile_form.html`

`perfil_email_form.html`

`password_reset_form.html`

`password_reset_done.html`

`password_reset_confirm.html`

`password_reset_complete.html`

`password_change_form.html`

`password_change_done.html`

 