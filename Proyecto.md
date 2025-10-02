
<img width="921" height="805" alt="image" src="https://github.com/user-attachments/assets/88a0b0b7-d68a-4814-bd10-f429e52d723e" />


1) Main

Propósito: Orquestar la aplicación de consola (CLI): inicializa la “bd” en archivos, maneja el login, muestra el menú y ejecuta las operaciones (altas, creación de citas y listados).

Variables principales:

SC (Scanner): lectura por consola.

FMT (DateTimeFormatter): formato yyyy-MM-dd HH:mm.

DOCTORES, PACIENTES, CITAS, ADMINS (Map…): “BD” en memoria.

Métodos clave:

main(...): llama a Db.init() y Db.loadAll(...), garantiza un admin por defecto, realiza login() y abre menu(). Al salir, puede invocar Db.saveAll(...).

login(): control de acceso (usuario/contraseña) con hasta 3 intentos.

menu(): menú principal y ruteo de opciones con manejo básico de errores.

altaDoctor(): pide datos, genera ID tipo D-###, guarda en memoria y persiste con Db.saveDoctores(...).

altaPaciente(): pide datos, genera ID tipo P-###, guarda y persiste con Db.savePacientes(...).

crearCita(): selecciona doctor y paciente, pide fecha/hora y motivo, valida conflictos (mismo doctor o paciente a la misma hora), genera ID C-###, guarda y persiste con Db.saveCitas(...).

listarDoctores(), listarPacientes(), listarCitas(): muestran registros.

Utilidades:
readNonEmpty(prompt) (entrada obligatoria),
parseFechaHora(str) (convierte a LocalDateTime con validación),
generarId(prefijo, existentes) (consecutivo seguro tipo D-001).

2) Doctor

Propósito: Representar a un doctor del consultorio.

Variables:

id (String): identificador único (ej. D-001).

nombreCompleto (String).

especialidad (String).

Métodos:

Getters: getId(), getNombreCompleto(), getEspecialidad().

toString(): representación legible para listados.

3) Paciente

Propósito: Representar a un paciente.

Variables:

id (String): identificador único (ej. P-001).

nombreCompleto (String).

Métodos:

Getters: getId(), getNombreCompleto().

toString(): representación legible para listados.

4) Cita

Propósito: Representar una cita médica y su relación con doctor y paciente.

Variables:

id (String): identificador único (ej. C-001).

fechaHora (LocalDateTime): fecha y hora de la cita.

motivo (String): motivo o descripción breve.

doctor (Doctor): referencia al doctor elegido.

paciente (Paciente): referencia al paciente elegido.

Métodos:

Getters: getId(), getFechaHora(), getMotivo(), getDoctor(), getPaciente().

toString(): imprime la cita con fecha/hora formateada y nombres de doctor/paciente.

Nota: aunque en disco se guarda por IDs, en memoria la cita mantiene referencias a objetos Doctor y Paciente para facilitar validaciones y listados.

5) Admin

Propósito: Control de acceso al sistema.

Variables:

usuario (String).

contrasena (String) — simple para práctica (no hashing fuerte).

Métodos:

getUsuario(): devuelve el nombre de usuario.

validar(contrasena): compara la contraseña recibida con la almacenada.

6) Db

Propósito: Persistencia simple en archivos CSV dentro de la carpeta db/ y autocreación si faltan carpeta/archivos. Aísla toda la lógica de lectura/escritura.

Constantes y configuración:

DB_DIR (Path): ruta db/.

DOCTORES_CSV, PACIENTES_CSV, CITAS_CSV (Path): rutas a cada CSV.

FMT (DateTimeFormatter): yyyy-MM-dd HH:mm.

Métodos principales:

init(): crea la carpeta db/ y, si no existen, los CSV con su encabezado.

loadAll(doctores, pacientes, citas): carga todos los CSV a memoria.

saveAll(doctores, pacientes, citas): guarda todos los mapas a sus CSV.

Por entidad:

loadDoctores(Map), saveDoctores(Collection).

loadPacientes(Map), savePacientes(Collection).

loadCitas(Map, doctores, pacientes), saveCitas(Collection)
(convierte fecha/hora con FMT y referencia doctor/paciente por ID).

Utilidades internas (privadas):

ensureFileWithHeader(file, header): crea archivo con encabezado si falta.

writeAll(file, lines): reescribe el archivo completo de forma segura.

escape(s): sanitiza texto para CSV (remueve comas del motivo).

Relación con Git:
La carpeta db/ incluye su propio .gitignore que ignora todo excepto el .gitignore mismo, para que los CSV no se suban al repositorio. Si db/ no existe en una máquina nueva, Db.init() la crea al iniciar el programa.

Cómo se integran

Main llama a Db.init() y Db.loadAll(...) al inicio; luego, tras cada alta/creación, invoca Db.save* correspondiente.

Doctor, Paciente, Cita, Admin son los modelos del dominio.

Db es la capa de persistencia (CSV), transparente para el resto de la lógica.