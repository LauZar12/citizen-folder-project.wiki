# Deliverable 1 – Proyecto Arquitectura de Software

**Integrantes:**

* Jonathan Betancur Espinosa
* Manuel Alejandro Quistial Jurado
* Laura Danniela Zárate Guerrero

---

## Overview del Proyecto:

### **Objetivo del Proyecto.**

Desarrollar la arquitectura de software del **Operador de Carpeta Ciudadana**, responsable de gestionar la afiliación, autenticación y transferencia segura de ciudadanos entre operadores, garantizando la interoperabilidad con el **Hub MinTIC (GovCarpeta)** y el cumplimiento de los requisitos de seguridad, disponibilidad y confidencialidad definidos por el marco nacional.

---

### **Alcance.**

El operador proporciona servicios para:

* Registro y verificación de ciudadanos.
* Autenticación y firma de documentos digitales.
* Almacenamiento y gestión de documentos certificados y temporales.
* Transferencia segura de ciudadanos entre operadores, validada por el Hub MinTIC.

---

### **Diagrama.**
<img width="4000" height="700" alt="Untitled diagram-2025-10-17-072503" src="https://github.com/user-attachments/assets/aa0236ba-9cdf-40ff-a141-c5e4a3f4a217" />

---

---

### **En resumen.**

La arquitectura propuesta garantiza **seguridad, interoperabilidad, resiliencia y observabilidad**, permitiendo al operador integrarse al ecosistema **Carpeta Ciudadana** de forma confiable, escalable y alineada con los estándares de calidad ISO 25010.

---

## Casos de uso:

|  Código | Caso de uso                  | Descripción                                                                                |
| :-----: | ---------------------------- | ------------------------------------------------------------------------------------------ |
| **CU1** | Crear ciudadano              | Alta de ciudadano en el operador y notificación al hub.                                    |
| **CU2** | Autenticación de usuarios    | Inicio de sesión en el portal del operador.                                                |
| **CU3** | Subir documentos             | Carga/descarga mediante URLs pre-firmadas; registro de metadatos.                          |
| **CU4** | Autenticar/Firmar documentos | Notificar autenticación de documento ante el hub.                                          |
| **CU5** | Transferencia de operador    | Transferencia directa operador–operador con confirmación y desafiliación posterior en hub. |

---

## Requisitos funcionales de la aplicación:

### **Gestión de cuentas y registro de ciudadanos.**

| Código     | Descripción                                                                                                                   |
| :--------- | :---------------------------------------------------------------------------------------------------------------------------- |
| **Rf 1.1** | El operador debe realizar un procedimiento de verificación del ciudadano.                                                     |
| **Rf 1.2** | El operador debe notificar a MinTic que el ciudadano es ahora cliente.                                                        |
| **Rf 1.3** | El sistema debe generar una cuenta de correo única para cada ciudadano al momento del registro.                               |
| **Rf 1.4** | El sistema debe garantizar que un ciudadano solo puede estar registrado ante un operador a la vez.                            |
| **Rf 1.5** | El sistema debe permitir al ciudadano solicitar la transferencia de un operador a otro desde la interfaz del operador actual. |
| **Rf 1.6** | El sistema debe validar que no exista afiliación activa previa al registrar un ciudadano nuevo.                               |

---

### **Almacenamiento y gestión de documentos.**

| Código     | Descripción                                                                                                                            |
| :--------- | :------------------------------------------------------------------------------------------------------------------------------------- |
| **Rf 2.1** | El sistema debe permitir al ciudadano almacenar documentos a perpetuidad.                                                              |
| **Rf 2.2** | El operador debe subir a la carpeta del ciudadano el documento de identidad firmado por la autoridad competente como parte del cierre. |
| **Rf 2.3** | El sistema debe limitar la cantidad de documentos no certificados por usuario.                                                         |
| **Rf 2.4** | El sistema debe mantener todos los documentos certificados sin importar su tamaño.                                                     |
| **Rf 2.5** | El ciudadano debe poder subir documentos temporales que no estén firmados.                                                             |
| **Rf 2.6** | El sistema debe mostrar los documentos publicados al ciudadano cuando ingresa a su carpeta.                                            |
| **Rf 2.7** | El ciudadano debe poder descargar los documentos para imprimirlos.                                                                     |

---

### **Interoperabilidad y flujo de documentos.**

| Código     | Descripción                                                                                                                                                                                         |
| :--------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Rf 3.1** | El sistema del operador debe ubicar al operador afiliado del ciudadano a través del centralizador del MinTIC.                                                                                       |
| **Rf 3.2** | El sistema debe hacer el envío de los documentos directamente entre operadores, sin pasar por el centralizador del MinTIC.                                                                          |
| **Rf 3.3** | El sistema debe enviar metadatos asociados junto con el documento, permitiendo: clasificarlo, identificarlo, contextualizarlo, determinar la entidad que lo avala y registrar sus fechas asociadas. |
| **Rf 3.4** | El sistema debe garantizar que todos los documentos electrónicos transferidos están firmados para asegurar su autenticidad.                                                                         |

---

## Requisitos no funcionales

|              | **Categoría**                                  | **Requisito**                                                                                                                    | **Calidad del servicio o Restricción asociada**            |
| :----------- | :--------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------- | :--------------------------------------------------------- |
| **Rnf 1.1**  | Disponibilidad                                 | Los documentos críticos deben estar disponibles con una disponibilidad mensual ≥ 99.9%.                                          | Documentos críticos ≥ 99.9% mensual.                       |
| **Rnf 1.2**  |                                                | La API del operador debe mantener una disponibilidad mensual ≥ 99.5%.                                                            | API del operador ≥ 99.5% mensual.                          |
| **Rnf 2.1**  | Confidencialidad                               | Los documentos solo pueden ser visibles por el usuario asociado y, temporalmente, por entidades autorizadas por el usuario.      | 0 exposiciones indebidas conocidas por periodo de reporte. |
| **Rnf 2.2**  |                                                | El control de acceso a documentos debe impedir accesos no autorizados.                                                           | Cobertura de ACLs efectiva.                                |
| **Rnf 3.1**  | Autenticación                                  | El portal del operador (ciudadano/admin) debe aplicar políticas de contraseña y soportar MFA opcional.                           | Políticas activas; MFA opcional habilitada.                |
| **Rnf 3.2**  |                                                | El canal operador↔operador debe usar mTLS y firmas HMAC u OAuth2 Client Credentials, con rotación de credenciales ≤ 180 días.    | mTLS habilitado; rotación ≤ 180 días.                      |
| **Rnf 4.1**  | Autorización                                   | Implementar controles de autorización por recurso (RBAC/ABAC) para carpeta/documento.                                            | 0 accesos indebidos en pruebas.                            |
| **Rnf 4.2**  |                                                | Garantizar 0 accesos indebidos a documentos en pruebas funcionales y de seguridad.                                               | 0 hallazgos críticos abiertos.                             |
| **Rnf 5.1**  | Rendimiento / Latencia                         | La emisión de URLs pre-firmadas debe cumplir p50 ≤ 200 ms y p95 ≤ 500 ms.                                                        | p50 ≤ 200 ms; p95 ≤ 500 ms.                                |
| **Rnf 5.2**  |                                                | El procesamiento de metadatos de transferencia operador↔operador debe cumplir p95 ≤ 2 s (excluye I/O de binario).                | p95 ≤ 2 s.                                                 |
| **Rnf 6.1**  | Usabilidad                                     | La interfaz debe ser utilizable por la población general, incluyendo usuarios con baja apropiación tecnológica.                  | Tasa de éxito ≥ 95 % en tareas clave.                      |
| **Rnf 6.2**  |                                                | Los flujos clave (registro, autenticación y subida) deben cumplir WCAG 2.1 AA.                                                   | Conformidad WCAG 2.1 AA.                                   |
| **Rnf 7.1**  | Escalabilidad                                  | La solución debe escalar para cobertura nacional sin violar SLOs.                                                                | SLOs mantenidos en picos.                                  |
| **Rnf 7.2**  |                                                | El tiempo de autoscaling ante picos debe ser < 60 s bajo la carga objetivo.                                                      | < 60 s.                                                    |
| **Rnf 8.1**  | Almacenamiento                                 | Los documentos certificados deben mantenerse sin limitación de tamaño.                                                           | Sin límite para certificados.                              |
| **Rnf 8.2**  |                                                | La plataforma de almacenamiento debe garantizar alta durabilidad de objetos (≈ 11×9).                                            | Durabilidad ≈ 11×9.                                        |
| **Rnf 9.1**  | Observabilidad                                 | Los flujos críticos (subida de documentos y transferencia) deben tener trazabilidad ≥ 90 % con métricas y logs correlacionables. | ≥ 90 % cobertura de trazas.                                |
| **Rnf 9.2**  |                                                | Deben existir tableros y alertas para disponibilidad, latencia y errores de los CU3 y CU5.                                       | Dashboards y alertas activos.                              |
| **Rnf 10.1** | Resiliencia                                    | Deben existir circuit breakers, timeouts y reintentos con backoff + jitter en llamadas externas.                                 | Estrategias activas y testeadas.                           |
| **Rnf 10.2** |                                                | Debe existir cola de mensajes con DLQ para fallos de ingestión/transferencia y una tasa de reintentos exitosos ≥ 95 %.           | ≥ 95 % reintentos exitosos; DLQ configurada.               |
| **Rnf 11.1** | Privacidad y logs                              | Se debe minimizar PII en logs y aplicar mascaramiento donde corresponda.                                                         | 0 PII sensible en logs.                                    |
| **Rnf 11.2** |                                                | La retención y borrado de logs deben cumplir la política definida para el proyecto.                                              | Retención conforme a política.                             |
| **Rnf 12.1** | Restricción Arquitectónica: Rol del hub MinTIC | El hub actúa como directorio y registro; no transporta documentos.                                                               | 0 payload cursado por el hub.                              |
| **Rnf 12.2** |                                                | Minimizar información y transacciones cursadas por el hub.                                                                       | Solo llamadas de registro/consulta.                        |
---

## Mapeo Requerimientos No Funcionales vs QoS

|                   | **Atributo de Calidad (QoS / ISO 25010)** | **SLI (Métrica)**                             | **SLO (Objetivo)**                                   | **Verificación / Evidencia**                              |
| :---------------- | :---------------------------------------- | :-------------------------------------------- | :--------------------------------------------------- | :-------------------------------------------------------- |
| **Rnf 1.1–1.2**   | Disponibilidad / Continuidad              | Uptime API; Uptime acceso a documentos        | API ≥ 99.5%/mes; Docs ≥ 99.9%/mes                    | Health checks, status page, reporte mensual               |
| **Rnf 2.1–2.2**   | Seguridad–Confidencialidad                | Incidentes/mes; % ACL correctas               | 0 incidentes; ≥ 99.99% ACL                           | Auditoría de permisos, revisión de logs, pentest          |
| **Rnf 3.1–3.2**   | Seguridad–Autenticación                   | Éxito login; adopción MFA; sesiones inválidas | ≥ 99% éxito; ≥ 30% MFA (opcional); 0 falsos críticos | Pruebas de login; telemetría de sesión; hardening cookies |
| **Rnf 4.1–4.2**   | Seguridad–Autorización                    | 401/403 mal configurados; cobertura de reglas | 0 exposiciones; ≥ 95% cobertura                      | Tests funcionales/seguridad; matriz RBAC/ABAC             |
| **Rnf 5.1–5.2**   | Eficiencia del rendimiento                | p50/p95 pre-firmadas; p95 metadatos O↔O       | 200/500 ms; 2 s                                      | Benchmarks; tracing; pruebas de carga                     |
| **Rnf 6.1–6.2**   | Usabilidad / Accesibilidad                | Éxito de tareas; conformidad WCAG             | ≥ 95% éxito; WCAG 2.1 AA                             | Pruebas con usuarios; auditoría axe/manual                |
| **Rnf 7.1–7.2**   | Capacidad / Elasticidad                   | RPS sostenido; tiempo de autoscaling          | Mantener SLOs; < 60 s                                | Stress/soak tests; capacity planning                      |
| **Rnf 8.1–8.2**   | Durabilidad / Capacidad                   | Durabilidad objetos; límites                  | Certificados sin límite; ≈ 11×9                      | Lifecycle; verificación de integridad                     |
| **Rnf 9.1–9.2**   | Monitorización / Trazabilidad             | Cobertura de trazas; dashboards/KPIs          | ≥ 90% trazabilidad; dashboards activos               | Tracing CU3/CU5; alertas                                  |
| **Rnf 10.1–10.2** | Confiabilidad–Tolerancia a fallos         | % reintentos OK; errores transitorios         | ≥ 95% reintentos OK; 0 pérdidas por timeout          | Circuit breakers; backoff+jitter; DLQ                     |
| **Rnf 11.1–11.2** | Seguridad–Cumplimiento/Privacidad         | PII en logs; retención                        | 0 PII sensible; retención OK                         | Escaneo de logs; políticas de retención/borrado           |
| **Rnf 12.1–12.2** | Eficiencia arquitectónica                 | Payload por hub; # transacciones              | 0 payload; solo registro/consulta                    | Revisión arquitectura; logs del hub                       |

---

