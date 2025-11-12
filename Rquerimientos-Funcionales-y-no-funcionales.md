# 🐾 Requerimientos Funcionales y No Funcionales – Vet Care Pro

## 📘 Descripción General
El sistema **Vet Care Pro** tiene como objetivo digitalizar y automatizar la gestión de una clínica veterinaria.  
Permitirá registrar mascotas y dueños, agendar consultas y vacunas, emitir certificados de vacunación y enviar recordatorios automáticos.

---

## ⚙️ Requerimientos Funcionales

| Nº | Requerimiento | Descripción |
|----|----------------|-------------|
| **RF-01** | **Gestión de usuarios y roles** | El sistema debe permitir registrar, autenticar y autorizar usuarios con roles: *Administrador, Veterinario* y *Dueño de mascota*. |
| **RF-02** | **Autenticación JWT** | El sistema debe implementar autenticación basada en tokens JWT para acceso seguro. |
| **RF-03** | **Registro de mascotas** | Los dueños deben poder registrar, modificar, eliminar y consultar sus mascotas. |
| **RF-04** | **Gestión de veterinarios** | El administrador debe poder registrar y administrar la información de los veterinarios. |
| **RF-05** | **Agenda de consultas** | Los dueños deben poder agendar citas y los veterinarios deben poder aceptarlas o rechazarlas. |
| **RF-06** | **Tipos de cita** | El sistema debe distinguir entre consultas generales y vacunaciones. |
| **RF-07** | **Registro de vacunas** | Los veterinarios deben poder registrar vacunas aplicadas a cada mascota. |
| **RF-08** | **Certificados de vacunación** | El sistema debe generar certificados PDF automáticamente al registrar una vacuna. |
| **RF-09** | **Descarga de certificados** | Los certificados deben poder descargarse o visualizarse. |
| **RF-10** | **Historial médico** | El sistema debe almacenar el historial médico completo de cada mascota. |
| **RF-11** | **Recordatorios automáticos** | El sistema debe enviar recordatorios antes de citas o fechas de revacunación. |
| **RF-12** | **Canales de notificación** | Las notificaciones deben poder enviarse por correo electrónico y ser escalables a SMS o WhatsApp. |
| **RF-13** | **Configuración de recordatorios** | El usuario debe definir con cuántos días de anticipación desea recibir recordatorios. |
| **RF-14** | **Conexión con MongoDB** | Todos los datos deben almacenarse en una base de datos MongoDB. |
| **RF-15** | **Auto-push a Git** | El sistema debe incluir un servicio que haga `git add`, `commit` y `push` automáticamente ante cambios locales. |
| **RF-16** | **README explicativo** | Debe existir un README en español que explique el uso, configuración y patrones aplicados. |
| **RF-17** | **Patrones de diseño** | Se deben aplicar patrones como Builder, Factory, Singleton o Facade solo cuando sean necesarios. |
| **RF-18** | **API REST** | Todas las operaciones deben exponerse mediante endpoints REST documentados (Swagger o SpringDoc). |

---

## 🧱 Requerimientos No Funcionales

| Nº | Requerimiento | Descripción |
|----|----------------|-------------|
| **RNF-01** | **Lenguaje y Framework** | El backend debe estar desarrollado en **Java Spring Boot**. |
| **RNF-02** | **Estructura del proyecto** | Todo el código debe ubicarse en una carpeta llamada `proyecto final`. |
| **RNF-03** | **Repositorio remoto** | El sistema debe sincronizarse con: [https://github.com/migueltovarb/ISWDISENO202502-2DavidSalas0273.git](https://github.com/migueltovarb/ISWDISENO202502-2DavidSalas0273.git). |
| **RNF-04** | **Código en inglés** | Todo el código, clases, variables y comentarios deben estar en inglés. |
| **RNF-05** | **Documentación en español** | El README y la Wiki deben estar completamente en español y bien explicados. |
| **RNF-06** | **Seguridad** | Los datos personales deben protegerse mediante JWT y cifrado. |
| **RNF-07** | **Escalabilidad** | La arquitectura debe permitir la adición de nuevos módulos. |
| **RNF-08** | **Disponibilidad** | El sistema debe estar disponible 24/7 y respaldar los datos de MongoDB. |
| **RNF-09** | **Mantenibilidad** | El código debe seguir buenas prácticas y estar modularizado. |
| **RNF-10** | **Rendimiento** | El sistema debe responder en menos de 2 segundos bajo carga normal. |
| **RNF-11** | **Usabilidad** | Las API deben ser intuitivas, con respuestas JSON claras. |
| **RNF-12** | **Portabilidad** | El sistema debe funcionar en entornos compatibles con Java 17+ y MongoDB. |
| **RNF-13** | **Pruebas automáticas** | Se deben implementar pruebas unitarias y de integración con JUnit o Mockito. |
| **RNF-14** | **Control de versiones** | Todo cambio debe registrarse automáticamente en Git mediante el auto-push. |
| **RNF-15** | **Privacidad** | El acceso a los datos médicos de las mascotas debe estar limitado según el rol del usuario. |
