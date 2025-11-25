# HU001 – Registro de Usuario
<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/julia/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/julia/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">

</head>

<body link="#467886" vlink="#96607D">


Identificador | HU001
-- | --
Nombre | Registro de usuario
Descripción | Como usuario nuevo, quiero registrarme en la plataforma   ingresando mis datos personales para poder crear una cuenta y acceder al   sistema.
Estructura alámbrica | <img width="422" height="547" alt="image" src="https://github.com/user-attachments/assets/1d0beb22-cdbc-4032-adda-fe3ede79f7e0" />



</body>

</html>
<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/julia/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/julia/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">

</head>

<div tabindex=-1>

<body link="#467886" vlink="#96607D">


## Criterios de Aceptación 
1. El formulario   debe permitir ingresar nombre completo, correo y contraseña.
2. El sistema valida   que el correo tenga formato válido.
3. El sistema   verifica que el correo no esté registrado previamente.
4. Debe mostrar   mensajes de error si faltan datos o el correo ya existe.
5. Debe mostrar   mensaje de éxito y redirigir al inicio de sesión.
</body>

</html>

# HU002 – Inicio de sesión
<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/julia/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/julia/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">

</head>

<div tabindex=-1></div>

<body link="#467886" vlink="#96607D">


Identificador | HU002
-- | --
Nombre | Inicio de sesión
Descripción | Como usuario registrado, quiero iniciar sesión   con mi correo y contraseña para acceder a mis funcionalidades.
Estructura   alámbrica | <img width="456" height="412" alt="image" src="https://github.com/user-attachments/assets/c268b242-3d7c-4314-b823-9d77a300edb1" />



</body>

</html>
<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/julia/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/julia/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">

</head>

<div tabindex=-1></div>

<div tabindex=-1>

<body link="#467886" vlink="#96607D">

## Criterios de Aceptación 

1. Debe   solicitar correo y contraseña.
2. El   sistema valida credenciales contra la base de datos.
3. En caso de error,   muestra mensaje indicando credenciales inválidas.
4. Debe permitir   mantener la sesión activa con JWT.
5. Redirige al   dashboard después del inicio exitoso.

</body>

</html>

# HU003 – Recuperar contraseña

<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/julia/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/julia/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">

</head>

<div tabindex=-1></div>

<div tabindex=-1></div>

<body link="#467886" vlink="#96607D">


Identificador | HU003
-- | --
Nombre | Recuperación   de contraseña
Descripción | Como   usuario, quiero recuperar mi contraseña mediante un enlace enviado a mi   correo electrónico.
Estructura alámbrica | <img width="506" height="354" alt="image" src="https://github.com/user-attachments/assets/f7d4757d-d737-4b13-899e-6364ac103159" />



</body>

</html>

<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/julia/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/julia/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">

</head>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1>

<body link="#467886" vlink="#96607D">


## Criterios de Aceptación
1.   Debe solicitar el correo registrado.
2.   Debe validar que el correo exista en el sistema. 
3.   Enviar un enlace temporal para restablecer contraseña. 
4.   Mostrar mensaje confirmando el envío del correo.
</body>

</html>

# HU004 – Cerrar sesión
<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/julia/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/julia/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">

</head>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<body link="#467886" vlink="#96607D">


Identificador | HU004
-- | --
Nombre | Cerrar   sesión
Descripción | Como   usuario, quiero cerrar sesión de manera segura para evitar accesos no   autorizados.
Estructura alámbrica | <img width="458" height="384" alt="image" src="https://github.com/user-attachments/assets/cce667dd-f29b-478a-b63b-831bb3828e31" />



</body>

</html>
<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/julia/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/julia/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">

</head>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1>

<body link="#467886" vlink="#96607D">


## Criterios de Aceptación
1. El sistema debe invalidar   el token al cerrar sesión.
2. Redirige a la pantalla de   inicio.
3. El usuario no puede volver   a acceder sin autenticarse nuevamente.

</body>

</html>

# HU005 – Visualizar parqueaderos disponibles
<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/julia/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/julia/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">

</head>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<body link="#467886" vlink="#96607D">


Identificador | HU005
-- | --
Nombre | Ver   parqueaderos
Descripción | Como   usuario, quiero ver todos los parqueaderos disponibles para seleccionar dónde   quiero reservar.
Estructura alámbrica | <img width="615" height="562" alt="image" src="https://github.com/user-attachments/assets/0bf53d39-d323-4c70-8f9b-d75e2c60076f" />


</body>

</html>
<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/julia/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/julia/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">

</head>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1>

<body link="#467886" vlink="#96607D">


## Criterios de Aceptación
1.   Mostrar lista con ubicación, nombre y tarifas.
2.   Debe permitir buscar/parquear por zona o nombre.  
3.   Debe mostrar disponibilidad general de cupos.



</body>

</html>

# HU006 – Visualizar cupos disponibles
<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/julia/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/julia/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">

</head>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<body link="#467886" vlink="#96607D">


Identificador | HU006
-- | --
Nombre | Ver   cupos
Descripción | Como   usuario, quiero ver cuántos cupos quedan disponibles en el parqueadero   seleccionado.
Estructura alámbrica | <img width="683" height="580" alt="image" src="https://github.com/user-attachments/assets/ce844051-1336-4eee-bfd7-472844329542" />

</body>

</html>

<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/julia/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/julia/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">

</head>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1>

<body link="#467886" vlink="#96607D">


## Criterios de Aceptación
1. Debe mostrar cupos libres y   ocupados.
2. Debe actualizar en tiempo   real o cada actualización del backend.
3. Permitir continuar a la   reserva.

</body>

</html>

# HU007 – Crear reserva
<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/julia/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/julia/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">

</head>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<body link="#467886" vlink="#96607D">


Identificador | HU007
-- | --
Nombre | Reservar   cupo
Descripción | Como   usuario, quiero reservar un cupo de parqueadero para asegurar disponibilidad   a la hora que lo necesite.
Estructura alámbrica | <img width="431" height="549" alt="image" src="https://github.com/user-attachments/assets/8333e813-3b53-4262-951e-cd7a726bc05a" />



</body>

</html>

<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/julia/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/julia/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">

</head>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1>

<body link="#467886" vlink="#96607D">


## Criterios de Aceptación
1. Permite seleccionar fecha y   hora.
2. Validar que existan cupos   disponibles.
3. Confirmar visualmente la   reserva. 
4. Guardar la reserva en la   base de datos. 
5. Mostrar el código o QR de   la reserva.

</body>

</html>

# HU008 – Cancelar reserva
<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/julia/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/julia/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">

</head>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<body link="#467886" vlink="#96607D">


Identificador | HU008
-- | --
Nombre | Cancelar   reserva
Descripción | Como   usuario, quiero cancelar una reserva antes de usarla debido a cambios de   planes.
Estructura alámbrica | <img width="457" height="412" alt="image" src="https://github.com/user-attachments/assets/844136fa-9232-4491-ab55-b5545bd5bf45" />


</body>

</html>
<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/julia/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/julia/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">

</head>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1>

<body link="#467886" vlink="#96607D">


## Criterios de Aceptación
1. Permitir cancelar antes de   la hora de inicio.
2. Mostrar mensaje de   confirmación.
3. Liberar el cupo   automáticamente.
4. Actualizar el estado de la   reserva.



</body>

</html>

# HU009 – Recibir notificación por correo
<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/julia/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/julia/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">

</head>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<body link="#467886" vlink="#96607D">


Identificador | HU009
-- | --
Nombre | Notificación   por correo
Descripción | Como   usuario, quiero recibir un correo de confirmación cada vez que haga una   reserva.
Estructura alámbrica | <img width="412" height="522" alt="image" src="https://github.com/user-attachments/assets/9f4966b2-6038-4498-bcf4-e86301a2f4a0" />



</body>

</html>
<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/julia/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/julia/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">

</head>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1>

<body link="#467886" vlink="#96607D">


## Criterios de Aceptación
1. El sistema genera correo   automático.
2. Debe incluir fecha, hora y   parqueadero.
3. Debe enviarse   inmediatamente después de la reserva.

</body>

</html>

# HU010 – Registrar ingreso al parqueadero
<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/julia/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/julia/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">

</head>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<body link="#467886" vlink="#96607D">


Identificador | HU010
-- | --
Nombre | Registro   de ingreso
Descripción | Como   empleado del parqueadero, quiero registrar el ingreso del vehículo para   iniciar el tiempo de uso.
Estructura alámbrica | <img width="423" height="542" alt="image" src="https://github.com/user-attachments/assets/a96c74d4-69bf-44cb-873b-f836dc26f0fd" />


</body>

</html>


<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/julia/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/julia/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">

</head>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1>

<body link="#467886" vlink="#96607D">


## Criterios de Aceptación
1. Permitir validar QR o   código de reserva.
2. Guardar la hora exacta de   ingreso.
3. Cambiar el estado del cupo   a "ocupado".
4. Mostrar mensaje de ingreso   registrado.



</body>

</html>

# HU011 – Registrar salida del parqueadero
<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/julia/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/julia/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">

</head>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<body link="#467886" vlink="#96607D">


Identificador | HU011
-- | --
Nombre | Registro   de salida
Descripción | Como   empleado del parqueadero, quiero registrar la salida del vehículo para   calcular el valor a pagar.
Estructura alámbrica | <img width="416" height="548" alt="image" src="https://github.com/user-attachments/assets/37913458-136e-46c1-aa6d-bedd98b2bcc9" />

</body>

</html>
<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/julia/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/julia/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">

</head>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1>

<body link="#467886" vlink="#96607D">


## Criterios de Aceptación
1. Registrar hora de salida.
2. Calcular el tiempo total   exacto.
3. Mostrar el valor total a   cobrar.
4. Actualizar estado del cupo   a "libre".

</body>

</html>

# HU012 – Calcular el cobro
<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/julia/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/julia/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">

</head>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<body link="#467886" vlink="#96607D">


Identificador | HU012
-- | --
Nombre | Calcular   cobro total
Descripción | Como   usuario, quiero que el sistema calcule automáticamente el valor de mi uso   según el tiempo en el parqueadero.
Estructura alámbrica | <img width="404" height="555" alt="image" src="https://github.com/user-attachments/assets/2e4aa43a-cc67-4955-a035-7d3b3137a2b0" />


</body>

</html>
<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/julia/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/julia/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">

</head>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1>

<body link="#467886" vlink="#96607D">


## Criterios de Aceptación
1. La tarifa debe calcularse   según tiempo exacto.
2. Debe mostrar desglose:   tiempo, tarifa, total.
3. Debe permitir ir a pantalla   de pago.

</body>

</html>

# HU013 – Realizar pago
<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/julia/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/julia/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">

</head>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<body link="#467886" vlink="#96607D">


Identificador | HU013
-- | --
Nombre | Pago   del servicio
Descripción | Como   usuario, quiero realizar el pago del servicio al finalizar mi uso del   parqueadero.
Estructura alámbrica | <img width="379" height="457" alt="image" src="https://github.com/user-attachments/assets/dc5f3a99-dba6-4b66-a4f9-27c2516d2b5d" />


</body>

</html>
<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/julia/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/julia/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">

</head>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1>

<body link="#467886" vlink="#96607D">


## Criterios de Aceptación
1. El pago debe ser único sin   almacenar medios.
2. Debe mostrar métodos   permitidos (PSE, tarjeta, etc.).
3. Debe mostrar confirmación   de pago exitoso.
4. Debe habilitar la factura.

</body>

</html>

# HU014 – Generar factura en PDF
<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/julia/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/julia/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">

</head>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<body link="#467886" vlink="#96607D">


Identificador | HU014
-- | --
Nombre | Factura   PDF
Descripción | Como   usuario, quiero recibir una factura en PDF después del pago.
Estructura alámbrica | <img width="423" height="547" alt="image" src="https://github.com/user-attachments/assets/02de8329-826e-4e13-8cbb-5b542007f241" />

</body>

</html>
<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/julia/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/julia/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">

</head>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1>

<body link="#467886" vlink="#96607D">


## Criterios de Aceptación
1. La factura debe generarse   en PDF automáticamente. 
2. Debe enviarse al correo. 
3. Debe poder descargarse   desde la plataforma.

</body>

</html>

# HU015 – Administrar parqueaderos (Admins)
<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/julia/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/julia/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">

</head>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<body link="#467886" vlink="#96607D">


Identificador | HU015
-- | --
Nombre | Gestión   de parqueaderos
Descripción | Como   administrador, quiero gestionar los parqueaderos (crear, editar, eliminar)   para mantener actualizada la información.
Estructura alámbrica | <img width="408" height="366" alt="image" src="https://github.com/user-attachments/assets/5c7dfcbb-cf67-48bd-9e65-66925c5e5172" />


</body>

</html>
<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/julia/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/julia/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">

</head>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1></div>

<div tabindex=-1>

<body link="#467886" vlink="#96607D">

## Criterios de Aceptación
1. Permitir crear parqueaderos   con nombre, dirección, tarifa y cupos.
2. Permitir editar campos   individuales.
3. Permitir eliminar   parqueaderos sin reservas activas.
4. Validar campos   obligatorios.
5. Mostrar mensajes de éxito y   error.

</body>

</html>
