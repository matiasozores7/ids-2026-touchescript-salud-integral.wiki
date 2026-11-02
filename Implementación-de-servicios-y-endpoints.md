
# Implementación de servicios y endpoints

## 1. Introducción

Esta sección documenta los servicios y endpoints REST implementados actualmente en el backend del sistema de gestión de turnos médicos.

Se detallan los endpoints desarrollados, sus métodos HTTP, funcionalidades y requisitos de acceso según el sistema de autenticación y autorización implementado.

**Estado:** documentación correspondiente a la implementación actual del backend.

---

## 2. Autenticación

| Método | Endpoint | Descripción | Acceso |
| :--- | :--- | :--- | :--- |
| `POST` | `/auth/registro` | Registra un nuevo paciente en el sistema. | Público |
| `POST` | `/auth/login` | Autentica al usuario y genera un token JWT. | Público |
| `POST` | `/auth/logout` | Cierra la sesión e invalida el token JWT. | Autenticado |

---

## 3. Consultorios

| Método | Endpoint | Descripción | Acceso |
| :--- | :--- | :--- | :--- |
| `GET` | `/consultorios` | Obtiene el listado paginado de consultorios. | Administrador |
| `POST` | `/consultorios` | Registra un nuevo consultorio. | Administrador |
| `PUT` | `/consultorios/{consultorio_id}` | Actualiza los datos de un consultorio existente. | Administrador |
| `DELETE` | `/consultorios/{consultorio_id}` | Da de baja un consultorio. | Administrador |

---

## 4. Médicos

| Método | Endpoint | Descripción | Acceso |
| :--- | :--- | :--- | :--- |
| `GET` | `/medicos` | Obtiene el listado paginado de médicos. | Administrador |
| `GET` | `/medicos/{medico_id}` | Obtiene los datos de un médico específico. | Administrador |
| `POST` | `/medicos` | Registra un nuevo médico y sus datos de acceso. | Administrador |
| `PATCH` | `/medicos/{medico_id}` | Modifica parcialmente los datos de un médico. | Administrador |
| `DELETE` | `/medicos/{medico_id}` | Da de baja un médico. | Administrador |

---

## 5. Pacientes

| Método | Endpoint | Descripción | Acceso |
| :--- | :--- | :--- | :--- |
| `GET` | `/pacientes` | Obtiene el listado de pacientes registrados. | No implementado |
| `POST` | `/pacientes` | Registra un nuevo paciente. | No implementado |
| `PUT` | `/pacientes/{paciente_id}` | Actualiza los datos de un paciente existente. | No implementado |
| `DELETE` | `/pacientes/{paciente_id}` | Da de baja un paciente. | No implementado |

---

## 6. Turnos

| Método | Endpoint | Descripción | Acceso |
| :--- | :--- | :--- | :--- |
| `PUT / PATCH` | `/turnos/{turno_id}/estado` | Actualiza el estado de un turno existente. | Administrador, Médico |
| `POST` | `/turnos/generar` | Genera turnos disponibles dentro de un rango de fechas, opcionalmente para un médico específico. | Administrador |
| `POST` | `/turnos` | Reserva un turno disponible para un paciente. | Paciente, Administrador |
| `GET` | `/turnos/mis-turnos` | Obtiene el listado paginado de turnos de un paciente, con posibilidad de filtrar por estado. | Paciente, Administrador |
| `PUT / PATCH` | `/turnos/{turno_id}/cancelar` | Cancela un turno previamente reservado. | Paciente, Administrador |
| `POST` | `/turnos/checkin` | Valida el token QR y registra el ingreso del paciente a la sala de espera. | Paciente, Administrador |
| `PUT / PATCH` | `/turnos/{turno_id}/atendido` | Marca un turno como atendido. | Administrador, Médico |
| `POST` | `/turnos/marcar-ausentes` | Identifica y marca como ausentes los turnos correspondientes. | Administrador |

---

## 7. Especialidades

| Método | Endpoint | Descripción | Acceso |
| :--- | :--- | :--- | :--- |
| `GET` | `/especialidades` | Obtiene el listado paginado de especialidades, incluyendo enlaces HATEOAS. | Administrador |
| `POST` | `/especialidades` | Registra una nueva especialidad. | Administrador |
| `PUT` | `/especialidades/{especialidad_id}` | Actualiza los datos de una especialidad existente. | Administrador |
| `DELETE` | `/especialidades/{especialidad_id}` | Elimina una especialidad existente. | Administrador |

## 8. Salud del sistema

| Método | Endpoint | Descripción | Acceso |
| :--- | :--- | :--- | :--- |
| `GET` | `/healthcheck` | Verifica la disponibilidad y el estado operativo de la API. | Público |

---

## 9. Servicios implementados

### Autenticación
- Registro de pacientes y creación de sus cuentas de usuario.
- Normalización de direcciones de correo electrónico.
- Verificación de correos electrónicos duplicados.
- Hashing de contraseñas para su almacenamiento seguro.
- Autenticación de usuarios mediante correo electrónico y contraseña.
- Verificación del estado activo de las cuentas.
- Generación de tokens JWT con información del usuario, rol y perfil asociado.
- Revocación de tokens durante el cierre de sesión.

### Gestión de consultorios
- Listado paginado de consultorios activos.
- Registro de nuevos consultorios.
- Actualización de los datos de consultorios existentes.
- Baja de consultorios.
- Validación de existencia y estado activo antes de realizar modificaciones o bajas.

### Dashboard y estadísticas
- Obtención de pacientes presentes en la sala de espera.
- Cálculo de la puntualidad de los pacientes según su hora de llegada y la hora programada del turno.
- Consulta de turnos agrupados por médico y especialidad.
- Cálculo del porcentaje de ocupación de los consultorios.
- Generación de estadísticas de ausentismo, incluyendo turnos agendados, atendidos, ausentes y cancelados.
- Cálculo del porcentaje general de ausentismo y su distribución por médico.
- Obtención del tiempo promedio de espera de los pacientes, tanto general como por médico.

### Gestión de médicos
- Listado paginado de médicos.
- Consulta de los datos de un médico específico.
- Registro de médicos junto con sus respectivas cuentas de usuario.
- Asociación de médicos con especialidades existentes.
- Actualización parcial de los datos personales y profesionales del médico.
- Validación de correos electrónicos duplicados.
- Baja lógica de médicos mediante la desactivación de su cuenta de usuario.
- Restricción de bajas cuando existen turnos reservados o confirmados pendientes.

### Gestión de pacientes
- Listado de pacientes registrados.
- Registro de pacientes y creación de sus respectivas cuentas de usuario.
- Asociación de pacientes con una cobertura médica.
- Actualización de datos personales y de cobertura.
- Baja lógica de pacientes mediante la desactivación de su cuenta de usuario.
- Validación de datos y control de correos electrónicos duplicados.

### Gestión de turnos
- Generación de turnos disponibles a partir de las agendas de los médicos y dentro de un rango de fechas determinado.
- Prevención de generación de turnos duplicados en horarios ya ocupados.
- Reserva de turnos disponibles para pacientes.
- Validación de disponibilidad y prevención de dobles reservas.
- Restricción de reservas duplicadas de un mismo paciente con el mismo médico en una fecha.
- Generación de tokens QR asociados a las reservas.
- Consulta paginada de los turnos de un paciente, con posibilidad de filtrar por estado.
- Cancelación de turnos reservados.
- Validación de transiciones permitidas entre estados de los turnos.
- Validación de códigos QR y registro del check-in de los pacientes.
- Control de la ventana horaria habilitada para realizar el check-in.
- Marcado automático de turnos como ausentes cuando expira el plazo de check-in.
- Registro de turnos atendidos una vez confirmado el ingreso del paciente.

### Gestión de especialidades
- Listado paginado de especialidades.
- Registro de nuevas especialidades.
- Validación de nombres duplicados.
- Actualización de los datos de especialidades existentes.
- Eliminación de especialidades.
- Restricción de eliminación cuando existen médicos asociados a la especialidad.

## 10. Características técnicas implementadas

### Autenticación y autorización

- Autenticación mediante JSON Web Tokens (JWT).
- Generación de tokens durante el inicio de sesión.
- Invalidación de tokens durante el cierre de sesión.
- Autorización basada en roles mediante decoradores.
- Identificación del usuario y su perfil mediante los claims del token.

### Paginación e hipermedia

- Paginación de resultados mediante parámetros `limit` y `offset`.
- Generación de enlaces HATEOAS para facilitar la navegación entre páginas de resultados.

### Gestión de turnos

- Generación automática de turnos disponibles dentro de un rango de fechas.
- Reserva y cancelación de turnos.
- Actualización de estados.
- Check-in mediante validación de tokens QR.
- Registro de turnos atendidos y ausentes.

---

## 11. Consideraciones

- Los endpoints del módulo de pacientes no cuentan actualmente con decoradores de autenticación o autorización.
- En el código, el endpoint `/auth/protegido` es una ruta de prueba prevista para su eliminación por eso no se indicó aca.
- En el módulo de turnos se documentan los permisos de administrador, médico y paciente. El rol de recepcionista se excluye de esta documentación debido a que su implementación no corresponde respecto a que operativamente no hay diferencia entre admin y recepcionista. 
- Los endpoints documentados corresponden al código desarrollado hasta el momento y no representan necesariamente la totalidad de las funcionalidades previstas para la versión final del sistema.
