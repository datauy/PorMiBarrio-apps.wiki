**SIGN IN:**

Ruta: ajax/sign_in
Parámetros:
email
password_sign_in

Retorna Json:
OK: {"name" => "<nombre>"}
Error: {"error" => 1}

**SIGN UP:**

url: auth/ajax/forgot_password
Parámetros:
form_email (email válido, ahora no estamos haciendo nada más que validar @ .algo, pero el sistema en realidad está configurado para buscar los mx, etc., capaz con una validación básica del lado de la app ya está).
name (el sistema busca string con un espacio [nombre apellido], digo por si lo querés validar antes)
password_register
identity_document (Se valida según norma)
phone (opcional)
Retorna JSON:
OK: {"message":"Email has been sent for confirmation","result":1}
Error: {"identity_document":"Por favor, introduce un documento válido","result":"0"}

Cuando el result viene en 0 te tiro los campos con error y el error.

**FORGOT PASSWORD:**

url: auth/ajax/forgot_password
Parámetros:
login_email
Respuesta (IDEM que create user)

**EDIT USER:**

url: auth/ajax/edit_user
Parámetros:
email
password_sign_in

Otro parámetros que dependen de la acción deseada:

   Redes sociales:
    twitter_link
    facebook_link
    twitter_unlink
    facebook_unlink

   Cambio de password:
    change-pass-submit
    new_password
    confirm

   Edición:
    new_email
    phone
    identity_document
    photo
    name