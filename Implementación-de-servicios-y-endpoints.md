
# Implementación de servicios y endpoints

## 1. Introducción

Esta sección documenta los servicios y endpoints REST implementados actualmente en el backend del sistema de gestión de turnos médicos.

Se detallan los endpoints desarrollados, sus métodos HTTP, funcionalidades y requisitos de acceso según el sistema de autenticación y autorización implementado.

Consideración: La columna acceso no es definitiva todavía ya que puede sufrir cambios a la hora de enfrentar problemas con la integración al frontend.

**Estado:** documentación correspondiente a la implementación actual del backend.

---


## Salud

| Método | Endpoint | Acceso (admin, paciente, medico) |
|---|---|---|
| GET | /api/healthcheck | Público |

## Autenticación

| Método | Endpoint | Acceso (admin, paciente, medico) |
|---|---|---|
| POST | /api/auth/registro | Público |
| POST | /api/auth/login | Público |
| POST | /api/auth/logout | JWT — cualquier rol |

## Pacientes

| Método | Endpoint | Acceso (admin, paciente, medico) |
|---|---|---|
| GET | /api/pacientes | paciente |
| POST | /api/pacientes | admin |
| PATCH | /api/pacientes/{paciente_id} | admin |
| DELETE | /api/pacientes/{paciente_id} | admin |

## Médicos

| Método | Endpoint | Acceso (admin, paciente, medico) |
|---|---|---|
| GET | /api/medicos | admin |
| GET | /api/medicos/{medico_id} | admin |
| POST | /api/medicos | admin |
| PATCH | /api/medicos/{medico_id} | admin |
| DELETE | /api/medicos/{medico_id} | admin |

## Especialidades

| Método | Endpoint | Acceso (admin, paciente, medico) |
|---|---|---|
| GET | /api/especialidades | admin |
| POST | /api/especialidades | admin |
| PUT | /api/especialidades/{especialidad_id} | admin |
| DELETE | /api/especialidades/{especialidad_id} | admin |

## Consultorios

| Método | Endpoint | Acceso (admin, paciente, medico) |
|---|---|---|
| GET | /api/consultorios | admin |
| POST | /api/consultorios | admin |
| PUT | /api/consultorios/{consultorio_id} | admin |
| DELETE | /api/consultorios/{consultorio_id} | admin |

## Agendas

| Método | Endpoint | Acceso (admin, paciente, medico) |
|---|---|---|
| POST | /api/agendas | admin |
| GET | /api/medicos/{medico_id}/agendas | JWT — cualquier rol |
| PUT | /api/agendas/{agenda_id} | admin |
| DELETE | /api/agendas/{agenda_id} | admin |

## Turnos y disponibilidad

| Método | Endpoint | Acceso (admin, paciente, medico) |
|---|---|---|
| PATCH | /api/turnos/{turno_id}/estado | admin, medico |
| POST | /api/turnos/generar | admin |
| POST | /api/turnos | admin, paciente |
| GET | /api/turnos/mis-turnos | admin, paciente |
| GET | /api/turnos/{turno_id}/qr | admin, paciente |
| PATCH | /api/turnos/{turno_id}/cancelar | admin, paciente |
| POST | /api/turnos/checkin | admin |
| PATCH | /api/turnos/{turno_id}/atendido | admin, medico |
| POST | /api/turnos/marcar-ausentes | admin |
| GET | /api/medicos/{medico_id}/dias-disponibles | JWT — cualquier rol |
| GET | /api/medicos/{medico_id}/horarios-disponibles | JWT — cualquier rol |

## Dashboard

| Método | Endpoint | Acceso (admin, paciente, medico) |
|---|---|---|
| GET | /api/dashboard/sala-espera | admin |
| GET | /api/dashboard/turnos-por-medico-especialidad | admin |
| GET | /api/dashboard/ocupacion-consultorios | admin |
| GET | /api/dashboard/ausentismo | admin |
| GET | /api/dashboard/tiempo-espera | admin |

---

## 2. Servicios implementados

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

## 3. Características técnicas implementadas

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

## 4. Consideraciones

- Los endpoints del módulo de pacientes no cuentan actualmente con decoradores de autenticación o autorización.
- En el módulo de turnos se documentan los permisos de administrador, médico y paciente. El rol de recepcionista se excluye de esta documentación debido a que su implementación no corresponde respecto a que operativamente no hay diferencia entre admin y recepcionista. 
- Los endpoints documentados corresponden al código desarrollado hasta el momento y no representan necesariamente la totalidad de las funcionalidades previstas para la versión final del sistema.
