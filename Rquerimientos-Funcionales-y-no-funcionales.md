# Requerimientos Funcionales

### Descripción General

Vet Care Pro es un sistema diseñado para digitalizar y simplificar las operaciones de una clínica veterinaria. Permite gestionar dueños y mascotas, programar consultas y vacunas, generar certificados y enviar recordatorios automáticos de manera rápida, ordenada y segura.

---

## Actores del Sistema

| ID | Actor | Descripción | Permisos |
|----|--------|-------------|-----------|
| **A1** | Administrador | Superusuario del sistema. Mantiene la plataforma operativa y gestiona la seguridad. | Gestiona usuarios, roles, configuraciones, reportes globales. |
| **A2** | Veterinario | Profesional encargado de consultas, tratamientos, diagnósticos y aplicación de vacunas. | Registrar y actualizar consultas, historial, vacunas, ver agenda. |
| **A3** | Recepcionista | Operador de atención al cliente y gestión de turnos. | Registrar dueños, mascotas, citas, modificar o cancelar citas. |
| **A4** | Dueño de Mascota | Cliente final que consulta información de sus mascotas. | Visualizar historial, próximas citas, certificados, vacunas. |
## Módulos del Sistema

| Nº | Módulo | Descripción |
|----|--------|-------------|
| **M1** | Login y Roles | Autenticación, recuperación de cuenta, control de acceso por perfil. |
| **M2** | Gestión de Usuarios | Creación, edición, eliminación y asignación de roles. |
| **M3** | Dueños y Mascotas | Registro, consulta y administración de datos médicos y generales. |
| **M4** | Citas y Consultas | Gestión completa de citas, consultas, diagnósticos y tratamientos. |
| **M5** | Vacunas y Certificados | Registro de vacunas, carnet digital y certificados PDF. |
| **M6** | Recordatorios y Notificaciones | Alertas automáticas de citas, vacunas y mensajes. |
| **M7** | Reportes | Reportes médicos, administrativos y de atención. |

### Módulo 1: Autenticación y Roles

| Nº | Requerimiento | Descripción |
|----|----------------|-------------|
| **RF1** | Inicio de sesión | El sistema debe permitir iniciar sesión mediante correo y contraseña. |
| **RF2** | Validación de credenciales | Las credenciales deben validarse contra la base de datos de usuarios. |
| **RF3** | Cierre de sesión | Debe permitir cerrar sesión de forma segura y eliminar tokens activos. |
| **RF4** | Control de acceso por rol | El sistema debe restringir vistas y operaciones según el rol (ADMIN, VET, RECEP, OWNER). |
| **RF5** | Registro de usuarios | Se debe permitir el registro de usuarios (dueños y veterinarios). |
| **RF6** | Registro con redes sociales | Permitir autenticación mediante Google/Facebook (OAuth2). |
| **RF7** | Autenticación de dos factores (2FA) | Permitir activar verificación adicional vía SMS o correo. |
| **RF8** | Recuperación de contraseña | Permitir restablecer contraseña mediante enlace temporal. |
| **RF9** | Tratamiento de datos personales | Gestionar y almacenar datos conforme a normativas de protección de datos. |

### Módulo 2: Gestión de Usuarios

| Nº | Requerimiento | Descripción |
|----|----------------|-------------|
| **RF10** | Creación de usuarios | El administrador debe poder crear usuarios manualmente. |
| **RF11** | Edición y eliminación de usuarios | El administrador podrá editar o desactivar usuarios. |
| **RF12** | Asignación de roles | Permitir asignar roles específicos a cada usuario. |
| **RF13** | Perfil de usuario | Permitir completar perfil con datos personales o profesionales. |
| **RF14** | Edición de perfil | Permitir actualización de foto, contacto y preferencias. |

### Módulo 3: Dueños y Mascotas

| Nº | Requerimiento | Descripción |
|----|----------------|-------------|
| **RF15** | Registro de dueños | Permitir registrar nuevos dueños con datos de contacto. |
| **RF16** | Registro de mascotas | Registrar mascotas con nombre, especie, raza, edad, peso, etc. |
| **RF17** | Asociación dueño-mascota | Toda mascota debe estar vinculada a un dueño. |
| **RF18** | Búsqueda de mascotas | Permitir buscar por nombre, dueño, documento o teléfono. |
| **RF19** | Edición de mascota | Permitir actualizar datos de la mascota. |
| **RF20** | Eliminación de mascotas | Permitir desactivar o eliminar mascotas si no tienen historial. |
| **RF21** | Ficha consolidada | Mostrar información completa de la mascota, citas, vacunas e historial. |

### Módulo 4: Citas y Consultas

| Nº | Requerimiento | Descripción |
|----|----------------|-------------|
| **RF22** | Registro de citas | Agendar citas seleccionando veterinario, fecha, hora y motivo. |
| **RF23** | Validación de disponibilidad | El sistema debe verificar que el veterinario no tenga conflicto. |
| **RF24** | Modificación de citas | Permitir reprogramar o cancelar citas. |
| **RF25** | Registro de consultas | Registrar diagnóstico, tratamiento, peso, evolución y archivos adjuntos. |
| **RF26** | Historial clínico | Guardar consultas, vacunas y procedimientos por mascota. |
| **RF27** | Última y próxima consulta | Mostrar información destacada en ficha de mascota. |

### Módulo 5: Vacunas y Certificados

| Nº | Requerimiento | Descripción |
|----|----------------|-------------|
| **RF28** | Registro de vacunas | Registrar vacunas aplicadas con fecha, lote, veterinario y observaciones. |
| **RF29** | Carnet digital | Generar carnet actualizado con estado de vacunación. |
| **RF30** | Certificado PDF | Generar certificado descargable con QR para verificación. |
| **RF31** | Próximas vacunas | Listar vacunas pendientes según especie y edad. |

### Módulo 6: Notificaciones y Recordatorios

| Nº | Requerimiento | Descripción |
|----|----------------|-------------|
| **RF32** | Recordatorio de citas | Enviar recordatorios automáticos previo a la consulta. |
| **RF33** | Recordatorio de vacunas | Notificar fechas próximas de revacunación. |
| **RF34** | Notificaciones internas | Alertas dentro del sistema para veterinarios y dueños. |
| **RF35** | Mensajería interna | Comunicación entre dueño y veterinario. |

### Módulo 7: Reportes

| Nº | Requerimiento | Descripción |
|----|----------------|-------------|
| **RF36** | Reporte de consultas | Consultas por veterinario o por periodo. |
| **RF37** | Reporte de atención | Mascotas atendidas en un intervalo de tiempo. |
| **RF38** | Reporte de citas | Citas programadas, canceladas o pendientes. |
| **RF39** | Exportación | Exportar reportes a PDF o Excel. |

---

# Requerimientos No Funcionales 

# Requerimientos No Funcionales (RNF)

Los siguientes RNF están redactados en formato de escenarios de calidad, siguiendo prácticas de ATAM e ISO 25010.

---

## **RNF1 – Usabilidad**
**Calidad:** Usabilidad  
**Versión:** 1.0

| Atributo | Descripción |
|---------|-------------|
| **Fuente** | Dueños de mascota, recepcionistas y veterinarios |
| **Estímulo** | Necesidad de realizar tareas sin capacitación previa |
| **Artefacto** | Interfaz web de VetCare Pro |
| **Ambiente** | Uso diario desde escritorio, tablet o móvil |
| **Respuesta** | Interfaz intuitiva, navegación coherente y retroalimentación clara |
| **Medida de Respuesta** | 90% de usuarios pueden completar tareas sin asistencia |

---

## **RNF2 – Seguridad**
**Calidad:** Seguridad  
**Versión:** 1.0

| Atributo | Descripción |
|---------|-------------|
| **Fuente** | Administrador del sistema / Auditoría |
| **Estímulo** | Intentos de acceso no autorizado o manipulación de datos clínicos |
| **Artefacto** | Módulo de autenticación, autorización y datos sensibles |
| **Ambiente** | Operación normal y accesos externos |
| **Respuesta** | Contraseñas encriptadas, JWT, control de roles y registro de intentos |
| **Medida de Respuesta** | 100% contraseñas en hash seguro + auditoría activa |

---

## **RNF3 – Escalabilidad**
**Calidad:** Escalabilidad  
**Versión:** 1.0

| Atributo | Descripción |
|---------|-------------|
| **Fuente** | Administrador / Infraestructura |
| **Estímulo** | Aumento de usuarios, citas y consultas concurrentes |
| **Artefacto** | Servidor de aplicación y base de datos |
| **Ambiente** | Alta demanda y picos de uso |
| **Respuesta** | Escalado sin degradación notable del servicio |
| **Medida de Respuesta** | Latencia < 2s con al menos 500 usuarios concurrentes |

---

## **RNF4 – Compatibilidad**
**Calidad:** Compatibilidad  
**Versión:** 1.0

| Atributo | Descripción |
|---------|-------------|
| **Fuente** | Usuario final |
| **Estímulo** | Acceso desde diferentes navegadores y dispositivos |
| **Artefacto** | Interfaz web (HTML/CSS/JS) |
| **Ambiente** | Chrome, Edge, Firefox, Safari (últimas 2 versiones) |
| **Respuesta** | Visualización y funcionamiento correctos |
| **Medida de Respuesta** | 100% de las funciones principales operativas |

---

## **RNF5 – Rendimiento**
**Calidad:** Rendimiento  
**Versión:** 1.0

| Atributo | Descripción |
|---------|-------------|
| **Fuente** | Usuarios y monitoreo del sistema |
| **Estímulo** | Consultas frecuentes como agendar citas o buscar mascotas |
| **Artefacto** | API del servidor y base de datos |
| **Ambiente** | Uso normal y picos de carga |
| **Respuesta** | Consultas optimizadas, caché y paginación |
| **Medida de Respuesta** | Respuesta promedio < 1s; carga inicial < 3s |

---

## **RNF6 – Mantenibilidad**
**Calidad:** Mantenibilidad  
**Versión:** 1.0

| Atributo | Descripción |
|---------|-------------|
| **Fuente** | Equipo de desarrollo |
| **Estímulo** | Modificar o extender funcionalidades |
| **Artefacto** | Código fuente y estructura del proyecto |
| **Ambiente** | Desarrollo continuo |
| **Respuesta** | Código modular, documentado y con separación por capas |
| **Medida de Respuesta** | Nuevos módulos integrados sin modificar >10% del código existente |

---

## **RNF7 – Disponibilidad**
**Calidad:** Disponibilidad  
**Versión:** 1.0

| Atributo | Descripción |
|---------|-------------|
| **Fuente** | Usuarios y personal clínico |
| **Estímulo** | Acceso en cualquier momento del día |
| **Artefacto** | Servidor, base de datos y módulos críticos |
| **Ambiente** | Producción 24/7 |
| **Respuesta** | Sistema disponible con respaldo automático |
| **Medida de Respuesta** | ≥ 99% uptime mensual |

---

## **RNF8 – Privacidad**
**Calidad:** Privacidad y confidencialidad médica  
**Versión:** 1.0

| Atributo | Descripción |
|---------|-------------|
| **Fuente** | Dueños de mascotas / Veterinarios |
| **Estímulo** | Intento de visualizar historial clínico sin permisos |
| **Artefacto** | Módulo de historial y control de roles |
| **Ambiente** | Operación normal y auditoría |
| **Respuesta** | Acceso restringido a información médica confidencial |
| **Medida de Respuesta** | 100% de accesos validados por rol |

---

## **RNF9 – Interoperabilidad**
**Calidad:** Interoperabilidad  
**Versión:** 1.0

| Atributo | Descripción |
|---------|-------------|
| **Fuente** | Administración / servicios externos |
| **Estímulo** | Integración con APIs externas (email, SMS, pagos, QR) |
| **Artefacto** | API REST del sistema |
| **Ambiente** | Producción |
| **Respuesta** | API bien documentada y modular |
| **Medida de Respuesta** | 100% de endpoints documentados en Swagger/OpenAPI |

---

## **RNF10 – Portabilidad**
**Calidad:** Portabilidad  
**Versión:** 1.0

| Atributo | Descripción |
|---------|-------------|
| **Fuente** | Equipo de despliegue |
| **Estímulo** | Migración de entorno (local → AWS, GCP, Docker) |
| **Artefacto** | Backend en Java Spring Boot |
| **Ambiente** | Linux, Windows, Docker, Cloud |
| **Respuesta** | Despliegue sin cambios en código |
| **Medida de Respuesta** | Aplicación ejecutable con un solo comando |


## Autoría
**Proyecto:** Vet Care Pro  
**Repositorio:** [https://github.com/migueltovarb/ISWDISENO202502-2DavidSalas0273.git](https://github.com/migueltovarb/ISWDISENO202502-2DavidSalas0273.git)  


