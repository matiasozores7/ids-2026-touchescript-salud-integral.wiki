# Alcance, Supuestos e Hipótesis del Proyecto

## 1. Alcance del Proyecto

### 1.1 Dentro del Alcance

#### Módulo Frontend (Pacientes)
* **Gestión y autenticación:** Registro e inicio de sesión seguro para pacientes.
* **Reserva de turnos online:** Flujo guiado para solicitar turnos seleccionando: *Especialidad ➔ Médico ➔ Día y Horario Disponible*.
* **Confirmación y Comprobantes:** Confirmación del turno con generación automática de un código QR único (visualizable en pantalla) enviado por correo electrónico, acompañado de opción de cancelación.
* **Gestión de "Mis Turnos":** Panel para consultar turnos activos y realizar cancelaciones dentro de los tiempos permitidos.
* **Diseño adaptativo:** Interfaz web *responsive* compatible con tablets y dispositivos móviles.

#### Módulo Backoffice (Administración y Recepción)
* **ABM (Altas, Bajas y Modificaciones):** Gestión integral de Médicos, Especialidades, Consultorios, Coberturas Médicas y Pacientes.
* **Configuración de Agendas:** Definición de la grilla de atención semanal/mensual por médico (días, rango horario, consultorio y duración por turno) para generación automática de disponibilidad.
* **Check-in en Recepción (Escaneo QR):** Módulo de escaneo para recepción que valida el QR del paciente, actualizando el estado del turno a `'confirmado'/'en sala de espera'` y registrando la hora exacta de llegada.
* **Gestión de Estados de Turno:** Manejo automático y manual de estados: `disponible`, `reservado`, `confirmado`, `atendido`, `cancelado` y `ausente`.
* **Dashboard informativo:** Visualización en tiempo real de la sala de espera del día (ordenada por llegada), estadísticas de ausentismo, ocupación de consultorios y tiempos de espera.

#### Módulo Backend y Base de Datos
* **API RESTful en Flask:** Endpoints en formato JSON.
* **Persistencia en MySQL:** Uso de SQL puro (sin ORM), manipulando fechas y horas mediante campos de tipo `DATETIME`.

---

### 1.2 Fuera del Alcance
1. Integración con pasarelas de pago online para el cobro de consultas.
2. Integración con sistemas de Historia Clínica Electrónica (HCE) o recetario digital.
3. Aplicación nativa móvil (resuelto mediante diseño web *responsive*).

---

## 2. Hipótesis y Supuestos del Sistema

### Supuestos
* **Ventana horaria para check-in por QR:** Se asume que el paciente podrá hacer el check-in mediante el escaneado de su QR por parte de los recepcionistas desde 15 minutos antes hasta 15 minutos después del horario del turno. En caso de que el check-in no ocurra dentro de ese margen, el sistema actualizará de forma automática el estado del turno a “ausente”.
* **Reserva de turnos:** Se asume que la API del backend realizará las validaciones necesarias para evitar solapamientos de turnos del mismo médico en el mismo horario.
* **Tiempos y Frecuencia de la Agenda:** Se asume que la agenda configurada por el administrador generará turnos con una duración fija configurable (por ejemplo, bloques de 20 o 30 minutos) dentro de la franja de atención del médico.
* **Dispositivo de Escaneo:** Se supone que el área de recepción dispone de un dispositivo (dispositivo móvil con cámara web o lector de código QR) conectado al sistema, donde el recepcionista escanea el QR del paciente para confirmar la presencia en la sala de espera.
* **Políticas de Cancelación:** Se asume que un paciente puede cancelar su turno a través del enlace/botón recibido en su mail hasta con un tiempo mínimo de anticipación (por ejemplo, 48 horas antes) para permitir que esa franja vuelva a quedar en estado "disponible".
* **Notificaciones:** Se asume que el envío del comprobante de reserva con el código QR integrado, se realiza notificando directamente al correo ingresado por el paciente.
* **Autenticación de administradores:** Se supone que las cuentas de administrador/recepcionista son precargadas directamente en la base de datos del sistema. Podrán autenticarse mediante un formulario de login que habilite la sesión para acceder al backoffice.
* **Autenticación de pacientes:** Se asume que los pacientes deberán registrarse mediante un formulario en el que ingresarán su nombre, apellido, correo electrónico y contraseña. Luego podrán iniciar sesión con sus credenciales para acceder a la plataforma y reservar turnos.
* **Estados de Turno:** Se asume que cada turno tendrá un estado que permitirá identificar su situación. El sistema actualizará dicho estado según las acciones realizadas, como la reserva, la cancelación, el check-in, la atención médica o la ausencia del paciente.
* **Especialidades de los médicos:** Se asume que un médico cuenta con una única especialidad principal asignada dentro de la plataforma (relación 1:M con la tabla Especialidades), simplificando la gestión de la agenda y la asignación de turnos sin requerir una tabla intermedia de relaciones múltiples.

### Hipótesis
* **Centralización de la gestión:** Se plantea que la implementación de una plataforma web centralizada permitirá reducir los errores de organización, evitar la superposición de turnos médicos y facilitar la administración de las agendas de los profesionales.
* **Control de asistencia optimizado:** Se plantea que la incorporación del check-in mediante códigos QR permitirá registrar las llegadas de los pacientes de manera más ordenada, mejorar la organización de la sala de espera y obtener información sobre el ausentismo para generar estadísticas.
* **Reducción de tiempos ociosos:** El sistema registrará las cancelaciones permitiendo la liberación de los horarios correspondientes, facilitando que otros pacientes puedan reservar esos turnos y reduciendo las franjas horarias ociosas.