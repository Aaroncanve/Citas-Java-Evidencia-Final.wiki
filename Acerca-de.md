La aplicación es de consola (se usa por texto). Al arrancar, crea la carpeta “db” y, si faltan, genera los archivos CSV (doctores, pacientes y citas). Luego carga esos datos a memoria y te pide iniciar sesión como administrador (por defecto: usuario “admin”, contraseña “1234”).

Una vez dentro, aparece un menú con estas opciones:

Alta de doctor: guarda un doctor con ID (por ejemplo D-001), nombre y especialidad.

Alta de paciente: guarda un paciente con ID (por ejemplo P-001) y nombre.

Crear cita: genera una cita con ID (por ejemplo C-001). Pide el ID del doctor y del paciente, fecha y hora en formato “yyyy-MM-dd HH:mm” y el motivo. Antes de guardar, valida que ni el doctor ni el paciente tengan otra cita a esa misma hora.

Listar: muestra doctores, pacientes o citas registradas.

Salir.

Cada vez que das de alta o creas una cita, la información se guarda en el CSV correspondiente dentro de “db” (así no se pierde al cerrar). La carpeta “db” tiene su propio .gitignore para que esos archivos no se suban al repositorio. Si ejecutas el programa en otra computadora o borras la carpeta “db”, al iniciar de nuevo se vuelve a crear automáticamente.