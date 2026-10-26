# Centro Médico Salud Integral - Touchescript

Bienvenido a la Wiki oficial del proyecto **Centro Médico Salud Integral**, desarrollado para la materia *Introducción al Desarrollo de Software (IDS)* por el equipo **Touchescript**.

Esta plataforma busca centralizar y optimizar la gestión integral de turnos médicos, reduciendo el ausentismo, agilizando el proceso de llegada de pacientes mediante tecnología QR y mejorando la organización de las agendas profesionales.

---

## Navegación de la Wiki

- **[Alcance y Supuestos](https://github.com/matiasozores7/ids-2026-touchescript-salud-integral/wiki/Alcance-y-Supuestos)**: Límites del sistema, módulos frontend/backoffice/backend, hipótesis de trabajo y reglas del negocio.
- **[API Endpoints](https://github.com/matiasozores7/ids-2026-touchescript-salud-integral/wiki/API-Endpoints)**: Documentación detallada de la arquitectura RESTful en Flask y especificación de endpoints.
- **[Esquema SQL y Base de Datos](https://github.com/matiasozores7/ids-2026-touchescript-salud-integral/wiki/Esquema-SQL-y-Base-de-Datos)**: Descripción del modelo relacional en MySQL, las tablas involucradas y sus relaciones funcionales.
- **[Mockup y Diseño Visual del Sistema](https://github.com/matiasozores7/ids-2026-touchescript-salud-integral/wiki/Mockup-y-Dise%C3%B1o-Visual-del-Sistema)**: Recorrido visual por las pantallas del flujo de pacientes y el backoffice, junto al enlace al entorno desplegado.

---

## Arquitectura Técnica Resumida

- **Backend:** API RESTful desarrollada en **Flask** que provee respuestas en formato JSON. Se utiliza la librería `requests` de Python para la comunicación cliente-servidor (sin peticiones asincrónicas en navegador como `fetch` o `axios`).
- **Base de Datos:** **MySQL** utilizando SQL puro (sin ORMs), gestionando fechas y horas de turnos mediante campos `DATETIME`.
- **Frontend / Backoffice:** Interfaz web responsive adaptable a dispositivos móviles y tablets.
- **Integraciones:** Generación y lectura de códigos QR para check-in instantáneo en recepción, con servicio de notificaciones vía correo electrónico.