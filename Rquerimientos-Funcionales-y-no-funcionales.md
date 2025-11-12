# 🐾 Requerimientos Funcionales y No Funcionales – Vet Care Pro

## 📘 Descripción General
El sistema **Vet Care Pro** busca digitalizar la gestión de una clínica veterinaria.  
Permitirá registrar mascotas y dueños, agendar consultas y vacunas, emitir certificados y enviar recordatorios automáticos.

---

## ⚙️ Requerimientos Funcionales

| Nº | Requerimiento | Enlace al Issue |
|----|----------------|----------------|
| **RF-01** | [Gestión de usuarios y roles](https://github.com/migueltovarb/ISWDISENO202502-2DavidSalas0273/issues/1) | Permitir registrar, autenticar y autorizar usuarios con roles: Administrador, Veterinario y Dueño de mascota. |
| **RF-02** | [Registro de mascotas](https://github.com/migueltovarb/ISWDISENO202502-2DavidSalas0273/issues/2) | Permitir registrar, modificar, eliminar y consultar mascotas asociadas a un dueño. |
| **RF-03** | [Agendar consultas veterinarias](https://github.com/migueltovarb/ISWDISENO202502-2DavidSalas0273/issues/3) | Permitir agendar citas de consulta o vacunación verificando la disponibilidad del veterinario. |
| **RF-04** | [Registro de vacunas y certificados](https://github.com/migueltovarb/ISWDISENO202502-2DavidSalas0273/issues/4) | Registrar vacunas aplicadas y generar automáticamente certificados PDF. |
| **RF-05** | [Recordatorios automáticos](https://github.com/migueltovarb/ISWDISENO202502-2DavidSalas0273/issues/5) | Enviar recordatorios antes de consultas y revacunaciones. |
| **RF-06** | [Historial médico de mascotas](https://github.com/migueltovarb/ISWDISENO202502-2DavidSalas0273/issues/6) | Guardar y mostrar el historial médico de cada mascota. |
| **RF-07** | [Seguridad por roles](https://github.com/migueltovarb/ISWDISENO202502-2DavidSalas0273/issues/7) | Controlar acceso según el rol del usuario (OWNER, VET, ADMIN). |
| **RF-08** | [Auto-push a Git remoto](https://github.com/migueltovarb/ISWDISENO202502-2DavidSalas0273/issues/8) | Subir automáticamente los cambios al repositorio remoto. |
| **RF-09** | [Documentación y patrones de diseño](https://github.com/migueltovarb/ISWDISENO202502-2DavidSalas0273/issues/9) | Incluir README detallado con patrones aplicados. |

---

## 🧱 Requerimientos No Funcionales

| Nº | Requerimiento | Descripción | Enlace al Issue |
|----|----------------|-------------|----------------|
| **RNF-01** | Lenguaje y Framework | El backend debe estar implementado en **Java Spring Boot**. | [Issue RNF-01](https://github.com/migueltovarb/ISWDISENO202502-2DavidSalas0273/issues/10) |
| **RNF-02** | Estructura del proyecto | Todo el código debe residir dentro de la carpeta `proyecto final`. | [Issue RNF-02](https://github.com/migueltovarb/ISWDISENO202502-2DavidSalas0273/issues/11) |
| **RNF-03** | Repositorio remoto | El sistema debe sincronizarse con [https://github.com/migueltovarb/ISWDISENO202502-2DavidSalas0273.git](https://github.com/migueltovarb/ISWDISENO202502-2DavidSalas0273.git) para control de versiones y auto-push. | [Issue RNF-03](https://github.com/migueltovarb/ISWDISENO202502-2DavidSalas0273/issues/12) |
| **RNF-04** | Código en inglés | Todo el código, clases y comentarios deben estar en inglés. | [Issue RNF-04](https://github.com/migueltovarb/ISWDISENO202502-2DavidSalas0273/issues/13) |
| **RNF-05** | Documentación en español | El README y la Wiki deben estar completamente en español. | [Issue RNF-05](https://github.com/migueltovarb/ISWDISENO202502-2DavidSalas0273/issues/14) |
| **RNF-06** | Seguridad | Los datos personales deben protegerse mediante cifrado y autenticación JWT. | [Issue RNF-06](https://github.com/migueltovarb/ISWDISENO202502-2DavidSalas0273/issues/15) |
| **RNF-07** | Escalabilidad | La arquitectura debe permitir agregar nuevos módulos sin reestructurar el sistema. | [Issue RNF-07](https://github.com/migueltovarb/ISWDISENO202502-2DavidSalas0273/issues/16) |
| **RNF-08** | Disponibilidad | El sistema debe estar disponible 24/7 y con respaldo de datos en MongoDB. | [Issue RNF-08](https://github.com/migueltovarb/ISWDISENO202502-2DavidSalas0273/issues/17) |
| **RNF-09** | Mantenibilidad | El código debe seguir buenas prácticas y patrones de diseño. | [Issue RNF-09](https://github.com/migueltovarb/ISWDISENO202502-2DavidSalas0273/issues/18) |
| **RNF-10** | Rendimiento | El sistema debe responder en menos de 2 segundos bajo carga normal. | [Issue RNF-10](https://github.com/migueltovarb/ISWDISENO202502-2DavidSalas0273/issues/19) |
| **RNF-11** | Usabilidad | Las API deben ser intuitivas y fáciles de consumir. | [Issue RNF-11](https://github.com/migueltovarb/ISWDISENO202502-2DavidSalas0273/issues/20) |
| **RNF-12** | Portabilidad | Debe poder ejecutarse en cualquier entorno compatible con Java 17+ y MongoDB. | [Issue RNF-12](https://github.com/migueltovarb/ISWDISENO202502-2DavidSalas0273/issues/21) |
| **RNF-13** | Pruebas automáticas | Se deben implementar pruebas unitarias e integración con JUnit o Mockito. | [Issue RNF-13](https://github.com/migueltovarb/ISWDISENO202502-2DavidSalas0273/issues/22) |
| **RNF-14** | Control de versiones | Todo cambio debe registrarse automáticamente mediante el sistema de auto-push. | [Issue RNF-14](https://github.com/migueltovarb/ISWDISENO202502-2DavidSalas0273/issues/23) |
| **RNF-15** | Privacidad | El acceso a datos médicos debe restringirse según el rol. | [Issue RNF-15](https://github.com/migueltovarb/ISWDISENO202502-2DavidSalas0273/issues/24) |

---

## 📄 Autoría
**Proyecto:** Vet Care Pro  
**Repositorio:** [https://github.com/migueltovarb/ISWDISENO202502-2DavidSalas0273.git](https://github.com/migueltovarb/ISWDISENO202502-2DavidSalas0273.git)  
**Desarrollado por:** Equipo ISW Diseño 2025-02

