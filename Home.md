# Centro Médico Salud Integral - Touchescript

Bienvenido a la Wiki oficial del proyecto **Centro Médico Salud Integral**, desarrollado para la materia *Introducción al Desarrollo de Software (IDS)* por el equipo **Touchescript**.

Esta plataforma busca centralizar y optimizar la gestión integral de turnos médicos, reduciendo el ausentismo, agilizando el proceso de llegada de pacientes mediante tecnología QR y mejorando la organización de las agendas profesionales.

---

## Navegación de la Wiki

- **[Alcance y Supuestos](Alcance-y-Supuestos)**: Límites del sistema, módulos frontend/backoffice/backend, hipótesis de trabajo y reglas del negocio.
- **[API Endpoints](API-Endpoints)**: Documentación detallada de la arquitectura RESTful en Flask y especificación de endpoints.
- **[Links y Recursos](Links-y-Recursos)**: Enlaces al repositorio, tablero de gestión, mockups y esquema de base de datos.

---

## Arquitectura Técnica Resumida

- **Backend:** API RESTful desarrollada en **Flask** que provee respuestas en formato JSON. Se utiliza la librería `requests` de Python para la comunicación cliente-servidor (sin peticiones asincrónicas en navegador como `fetch` o `axios`).
- **Base de Datos:** **MySQL** utilizando SQL puro (sin ORMs), gestionando fechas y horas de turnos mediante campos `DATETIME`.
- **Frontend / Backoffice:** Interfaz web responsive adaptable a dispositivos móviles y tablets.
- **Integraciones:** Generación y lectura de códigos QR para check-in instantáneo en recepción, con servicio de notificaciones vía correo electrónico.