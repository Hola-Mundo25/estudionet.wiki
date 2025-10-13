Contenido Técnico y Finalización 13/10/25
Frontend :
Producción del  sitio web de la tienda navegable con estructura HTML, semántica, estilos CSS y Bootstrap. Páginas web requeridas como mínimo: Home, quienes somos, contacto, galería de productos o servicios con posibilidad de acceder a la descripción de cada producto o servicio (mínimo 4 elementos). Aplicar Web Semántica en toda la web (etiquetas HTML). incorporar favicon.
Formularios login y registro con sus respectivas validaciones y mensajes personalizados al usuario. Ej. validar por tipos de inputs (text, number, email, date, select, segun lo que se requiera), agregar maxlenght y minlenght en los campos nombres, apellido, si solicitan DNI, usar MIN=1000000 MAX=99999999, por ejemplo. Definir nombres de variables dentro del formulario.
Formulario de Contacto: También debe tener las mismas validaciones que los otros formularios anteriores. Además, debe poder enviarse a un correo definido por el grupo mediante el sitio de servicio SMTP. (ver sugerencias en el foro de Programación Web). en el siguiente enlace:
https://acceso.ispc.edu.ar/mod/forum/discuss.php?d=81897#p187318 

ACLARACIÓN en relación a validaciones:
Se debe evidenciar validaciones mediante html. Ej. max, min, email, etc.
Se debe evidenciar como mínimo las siguientes validaciones y curso de acción mediante javascript.
1- Login. Se debe validar un usuario y contraseña (por ahora hardcodear en variables los datos). Si el usuario ingresa correctamente las credenciales, se deberá navegar a la landing page. 
2- Registro de Usuario. Mediante javascript se debe validar  que la contraseña y el reingreso de la contraseña sean iguales. Si la validación tanto del formulario (html) como javascript pasa, entonces navegar a la página de login o inicio de sesión. 

Pasa las validaciones de html y css de la W3C. Links: https://validator.w3.org/ y https://jigsaw.w3.org/css-validator/ 
Pasa las validaciones de Lighthouse. F12->Lighthouse.

Subir a producción el Frontend en GitHub Actions/Pages o en un hosting remoto


Backend
Creación de la base de datos. Entregar script de la base de datos.
Modelo de Caso de Uso de cada modularización.
CRUD de Producto o Servicio (Python, 1 mínimo),  y listados (de productos  por ejemplo).
Por consola mostrar listado de productos o servicios, alguna de las consulta deberá utilizar JOIN entre tablas.
Diagrama de Clases, Modelo Relacional y DER ACTUALIZADOS
