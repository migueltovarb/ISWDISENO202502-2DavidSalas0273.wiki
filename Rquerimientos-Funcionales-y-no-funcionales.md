# Requerimientos Funcionales y No Funcionales – Vet Care Pro

##  Descripción General
El sistema **Vet Care Pro** tiene como objetivo digitalizar y automatizar la gestión de una clínica veterinaria.  
Permitirá registrar mascotas y dueños, agendar consultas y vacunas, emitir certificados de vacunación y enviar recordatorios automáticos.

---

##  Requerimientos Funcionales

| Nº | Requerimiento | Descripción |
|----|----------------|-------------|
| **RF-001** | **Gestión de usuarios y roles** | El sistema debe permitir registrar, autenticar y autorizar usuarios con roles: *Administrador, Veterinario* y *Dueño de mascota*. |
| **RF-002** | **Autenticación JWT** | El sistema debe implementar autenticación basada en tokens JWT para acceso seguro. |
| **RF-003** | **Registro de mascotas** | Los dueños deben poder registrar, modificar, eliminar y consultar sus mascotas. |
| **RF-004** | **Gestión de veterinarios** | El administrador debe poder registrar y administrar la información de los veterinarios. |
| **RF-005** | **Agenda de consultas** | Los dueños deben poder agendar citas y los veterinarios deben poder aceptarlas o rechazarlas. |
| **RF-006** | **Tipos de cita** | El sistema debe distinguir entre consultas generales y vacunaciones. |
| **RF-007** | **Registro de vacunas** | Los veterinarios deben poder registrar vacunas aplicadas a cada mascota. |
| **RF-008** | **Certificados de vacunación** | El sistema debe generar certificados PDF automáticamente al registrar una vacuna. |
| **RF-009** | **Descarga de certificados** | Los certificados deben poder descargarse o visualizarse. |
| **RF-010** | **Historial médico** | El sistema debe almacenar el historial médico completo de cada mascota. |
| **RF-011** | **Recordatorios automáticos** | El sistema debe enviar recordatorios antes de citas o fechas de revacunación. |
| **RF-012** | **Canales de notificación** | Las notificaciones deben poder enviarse por correo electrónico y ser escalables a SMS o WhatsApp. |
| **RF-013** | **Configuración de recordatorios** | El usuario debe definir con cuántos días de anticipación desea recibir recordatorios. |
| **RF-014** | **Conexión con MongoDB** | Todos los datos deben almacenarse en una base de datos MongoDB. |
| **RF-015** | **Auto-push a Git** | El sistema debe incluir un servicio que haga `git add`, `commit` y `push` automáticamente ante cambios locales. |
| **RF-016** | **README explicativo** | Debe existir un README en español que explique el uso, configuración y patrones aplicados. |
| **RF-017** | **Patrones de diseño** | Se deben aplicar patrones como Builder, Factory, Singleton o Facade solo cuando sean necesarios. |
| **RF-018** | **API REST** | Todas las operaciones deben exponerse mediante endpoints REST documentados (Swagger o SpringDoc). |

---

## 🧱 Requerimientos No Funcionales

| Nº | Requerimiento | Descripción |
|----|----------------|-------------|
| **RNF-001** | **Lenguaje y Framework** | El backend debe estar desarrollado en **Java Spring Boot**. |
| **RNF-002** | **Estructura del proyecto** | Todo el código debe ubicarse en una carpeta llamada `proyecto final`. |
| **RNF-003** | **Repositorio remoto** | El sistema debe sincronizarse con: [https://github.com/migueltovarb/ISWDISENO202502-2DavidSalas0273.git](https://github.com/migueltovarb/ISWDISENO202502-2DavidSalas0273.git). |
| **RNF-004** | **Código en inglés** | Todo el código, clases, variables y comentarios deben estar en inglés. |
| **RNF-005** | **Documentación en español** | El README y la Wiki deben estar completamente en español y bien explicados. |
| **RNF-006** | **Seguridad** | Los datos personales deben protegerse mediante JWT y cifrado. |
| **RNF-007** | **Escalabilidad** | La arquitectura debe permitir la adición de nuevos módulos. |
| **RNF-008** | **Disponibilidad** | El sistema debe estar disponible 24/7 y respaldar los datos de MongoDB. |
| **RNF-009** | **Mantenibilidad** | El código debe seguir buenas prácticas y estar modularizado. |
| **RNF-010** | **Rendimiento** | El sistema debe responder en menos de 2 segundos bajo carga normal. |
| **RNF-011** | **Usabilidad** | Las API deben ser intuitivas, con respuestas JSON claras. |
| **RNF-012** | **Portabilidad** | El sistema debe funcionar en entornos compatibles con Java 17+ y MongoDB. |
| **RNF-013** | **Pruebas automáticas** | Se deben implementar pruebas unitarias y de integración con JUnit o Mockito. |
| **RNF-014** | **Control de versiones** | Todo cambio debe registrarse automáticamente en Git mediante el auto-push. |
| **RNF-015** | **Privacidad** | El acceso a los datos médicos de las mascotas debe estar limitado según el rol del usuario. |
