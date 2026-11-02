# Documentación de API Endpoints

La comunicación entre la interfaz y el servidor se realiza mediante una API RESTful que maneja intercambios en formato **JSON**.

---

## Autenticación
| Método | Endpoint | Descripción |
| :--- | :--- | :--- |
| `POST` | `/api/auth/registro` | Registrar un nuevo paciente |
| `POST` | `/api/auth/login` | Iniciar sesión |
| `POST` | `/api/auth/logout` | Cerrar la sesión actual |

---

## Especialidades
| Método | Endpoint | Descripción |
| :--- | :--- | :--- |
| `GET` | `/api/especialidades` | Listar todas las especialidades disponibles |
| `POST` | `/api/especialidades` | Crear una nueva especialidad |
| `PUT` | `/api/especialidades/<id>` | Modificar el nombre o descripción de una especialidad |
| `DELETE` | `/api/especialidades/<id>` | Eliminar una especialidad existente |

---

## Coberturas
| Método | Endpoint | Descripción |
| :--- | :--- | :--- |
| `GET` | `/api/coberturas` | Listar todas las coberturas |
| `POST` | `/api/coberturas` | Crear nueva cobertura |
| `PUT` | `/api/coberturas/<id>` | Modificar cobertura |
| `DELETE` | `/api/coberturas/<id>` | Eliminar cobertura |

---

## Consultorios
| Método | Endpoint | Descripción |
| :--- | :--- | :--- |
| `GET` | `/api/consultorios` | Obtener la lista de consultorios |
| `POST` | `/api/consultorios` | Registrar un nuevo consultorio |
| `PUT` | `/api/consultorios/<id>` | Modificar el número o datos de un consultorio |
| `DELETE` | `/api/consultorios/<id>` | Eliminar un consultorio |

---

## Usuarios
| Método | Endpoint | Descripción |
| :--- | :--- | :--- |
| `GET` | `/api/usuarios` | Listar la totalidad de usuarios registrados |
| `GET` | `/api/usuarios/<id>` | Seleccionar y obtener datos de un usuario por su ID |
| `PATCH` | `/api/usuarios/<id>` | Actualizar parcialmente los datos del usuario |

---

## Pacientes
| Método | Endpoint | Descripción |
| :--- | :--- | :--- |
| `GET` | `/api/pacientes` | Listar pacientes (JOIN usuarios + pacientes + coberturas) |
| `GET` | `/api/pacientes/<id>` | Obtener perfil completo de un paciente específico |
| `POST` | `/api/pacientes` | Registrar un paciente desde el Backoffice (crea usuario + paciente) |
| `PATCH` | `/api/pacientes/<id>` | Actualizar datos del paciente (ej: cambiar cobertura_id) |
| `DELETE` | `/api/pacientes/<id>` | Eliminar/Dar de baja a un paciente |

---

## Médicos
| Método | Endpoint | Descripción |
| :--- | :--- | :--- |
| `GET` | `/api/medicos` | Listar médicos (JOIN usuarios + medicos + especialidades) |
| `GET` | `/api/medicos/<id>` | Ver perfil detallado de un médico |
| `POST` | `/api/medicos` | Registrar perfil de médico asociado a un usuario |
| `PATCH` | `/api/medicos/<id>` | Modificar especialidad o datos del médico |
| `DELETE` | `/api/medicos/<id>` | Eliminar/Dar de baja a un médico|
---

## Agendas
| Método | Endpoint | Descripción |
| :--- | :--- | :--- |
| `GET` | `/api/agendas/medico/<id>` | Consultar la configuración semanal/mensual de un médico |
| `POST` | `/api/agendas` | Configurar la agenda de días y horarios de atención |
| `PUT` | `/api/agendas/<id>` | Reemplazar íntegramente la configuración de días/horarios |

---

## Turnos
| Método | Endpoint | Descripción |
| :--- | :--- | :--- |
| `GET` | `/api/turnos/disponibles` | Obtener los días y horarios con disponibilidad de turno |
| `GET` | `/api/turnos/mis-turnos` | Obtener los turnos reservados del paciente logueado
| `GET` | `/api/turnos/<id>` | Recuperar datos de un turno específico (usado al escanear QR) |
| `POST` | `/api/turnos` | Crear una reserva de turno y disparar el envío de correo con QR |
| `PATCH` | `/api/turnos/<id>/checkin` | Registrar el check-in del paciente y la hora exacta de llegada |
| `PATCH` | `/api/turnos/<id>/cancelar` | Cancelar un turno previamente reservado |
| `PATCH` | `/api/turnos/<id>/estado` | Modificar manualmente el estado de un turno desde Backoffice |

---

## Dashboard y reportes
| Método | Endpoint | Descripción |
| :--- | :--- | :--- |
| `GET` | `/api/dashboards/sala-espera` | Obtener orden de llegada del día para recepción |
| `GET` | `/api/dashboards/estadisticas` | Métricas de ausentismo, ocupación de consultorios y demoras

---

## Consideraciones

- La implementación actual de los endpoints presenta diferencias respecto del diseño de API REST definido inicialmente. Estas modificaciones responden a decisiones tomadas durante el desarrollo y no implican que todas las funcionalidades originalmente planificadas se encuentren implementadas. Para identificar las diferencias, funcionalidades pendientes y modificaciones realizadas, consultar la sección de estado de implementación.
