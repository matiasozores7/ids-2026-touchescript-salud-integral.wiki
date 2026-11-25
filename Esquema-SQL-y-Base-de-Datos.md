# Esquema SQL y Base de Datos

El sistema utiliza **MySQL** como motor de persistencia relacional, implementando SQL puro sin ORMs y manejando las fechas y horas de los turnos en un campo único de tipo `DATETIME`.

## Diagrama Entidad-Relación (DER)

A continuación se muestra el esquema de relaciones implementado en la base de datos del centro médico:
 
<img width="100%" alt="Diagrama Entidad-Relación"  src="https://github.com/user-attachments/assets/70291bf5-1654-4820-9265-a6e847aa196b" />


---

## Descripción de Tablas y Relaciones

### 1. Usuarios
Es la tabla central encargada de gestionar el acceso, la autenticación y los roles de todos los usuarios de la plataforma.
- **Atributos principales:** `id (PK)`, `nombre`, `email`, `password_hash`, `rol`.
- **Relaciones:** Se conecta de forma directa mediante una relación de uno a uno con la tabla **Pacientes** y con la tabla **Medicos**, permitiendo identificar qué usuario da origen a un perfil médico o de paciente.

### 2. Pacientes
Representa a los usuarios con rol de pacientes dentro del sistema médico.
- **Atributos principales:** `id (PK)`, `usuario_id (FK)`, `cobertura_id (FK)`.
- **Relaciones:** 
  - Posee una relación de uno a uno con **Usuarios** a través de `usuario_id` para heredar los datos de acceso.
  - Mantiene una relación de muchos a uno con la tabla **Coberturas** mediante `cobertura_id`, ya que un paciente está asociado a una obra social o prepaga, pero una cobertura puede tener muchos pacientes vinculados.
  - Se relaciona de uno a muchos con la tabla **Turnos**, dado que un paciente puede reservar múltiples turnos a lo largo del tiempo.

### 3. Coberturas
Catálogo que almacena las diferentes obras sociales o prepagas disponibles para los pacientes.
- **Atributos principales:** `id (PK)`, `nombre`.
- **Relaciones:** Se conecta de uno a muchos con la tabla **Pacientes**, indicando la cobertura médica que posee cada uno.

### 4. Medicos
Almacena el perfil profesional y laboral de los doctores que atienden en la clínica.
- **Atributos principales:** `id (PK)`, `usuario_id (FK)`, `especialidad_id (FK)`.
- **Relaciones:**
  - Se vincula de uno a uno con **Usuarios** mediante `usuario_id`.
  - Se conecta de muchos a uno con **Especialidades** a través de `especialidad_id`, ya que un médico posee una especialidad principal, pero una especialidad puede agrupar a varios profesionales.
  - Mantiene una relación de uno a muchos con la tabla **Agendas**, permitiendo configurar múltiples horarios de atención.
  - Se relaciona de uno a muchos con la tabla **Turnos**, ya que un médico gestiona su propia agenda de turnos asignados con pacientes.

### 5. Especialidades
Listado de las ramas de la medicina que ofrece el centro médico.
- **Atributos principales:** `id (PK)`, `nombre`, `descripcion`.
- **Relaciones:** Se relaciona de uno a muchos con la tabla **Medicos**, clasificando a los profesionales según su área de especialización.

### 6. Consultorios
Espacios físicos e instalaciones disponibles dentro de la clínica para las consultas.
- **Atributos principales:** `id (PK)`, `numero_sala`, `piso`.
- **Relaciones:** 
  - Se conecta de uno a muchos con la tabla **Agendas** para definir en qué sala transcurre la atención programada.
  - Se relaciona de uno a muchos con la tabla **Turnos** para registrar en qué consultorio específico se efectúa la atención médica.

### 7. Agendas
Define la disponibilidad horaria y la planificación semanal de atención de cada profesional.
- **Atributos principales:** `id (PK)`, `medico_id (FK)`, `consultorio_id (FK)`, `dia_semana`, `hora_inicio`, `hora_fin`, `duracion_turno`.
- **Relaciones:**
  - Se vincula de muchos a uno con la tabla **Medicos** a través de `medico_id`.
  - Se vincula de muchos a uno con la tabla **Consultorios** a través de `consultorio_id` para asociar la franja horaria a una sala física determinada.

### 8. Turnos
Tabla transaccional más importante del sistema, encargada de registrar las reservas, los estados y el ciclo de vida de la atención.
- **Atributos principales:** `id (PK)`, `medico_id (FK)`, `paciente_id (FK)`, `consultorio_id (FK)`, `fecha_hora`, `fecha_hora_llegada`, `estado`, `qr_token`.
- **Relaciones:** Actúa como tabla puente principal al relacionarse de muchos a uno con **Medicos**, con **Pacientes** y con **Consultorios**, uniendo todos los actores necesarios para que ocurra una cita médica.

### 9. Medicos_Coberturas
Tabla intermedia encargada de asociar qué obras sociales o prepagas acepta cada profesional.
- **Atributos principales:** `medico_id (PK, FK)`, `cobertura_id (PK, FK)`.
- **Relaciones:** 
  - Se vincula de muchos a uno con la tabla **Medicos** a través de `medico_id`.
  - Se vincula de muchos a uno con la tabla **Coberturas** a través de `cobertura_id`, resolviendo la relación de muchos a muchos entre médicos y coberturas mediante una clave primaria compuesta.

### 10. Tokens_Revocados
Tabla de seguridad encargada de almacenar los identificadores únicos de los tokens JWT que fueron invalidados antes de su expiración.
- **Atributos principales:** `jti (PK)`, `fecha_expiracion`.
- **Relaciones:** Funciona como una tabla independiente sin claves foráneas, consultada durante la validación de sesiones para bloquear el acceso con tokens cerrados.