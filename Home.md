# [Definición HU](https://github.com/UDFJDC-ModelosProgramacion/MP_202610_G81_E2_Front/wiki/DEFINICION-DE-LA-HISTORIAS-DE-USUARIO)

| Persona   | Módulo         | Historias de Usuario                             |
|-----------|----------------|----------------------------------------------------|
| Sofía Rivera Fernández  | Usuarios/Auth  | HU01 Registro<br>HU02 Login<br>HU03 Editar perfil          |
| Karen Johanna Cabezas Herrera | Shelters       | HU04 Crear shelter<br>HU05 Listar shelters                |
| Sergio Leonardo Moreno Granado | Pets           | HU06 Ver detalle<br>HU07 Crear mascota<br>HU08 Listar mascotas<br>HU09 Ver detalle |
| Anderson Danilo Bonilla Martínez | Adopciones     | HU10 Solicitar<br>HU11 Aprobar/Rechazar<br>HU12 Ver estado |
| Juan David Díaz Páez | Reviews/Extras | HU13 Crear review<br>HU14 Ver reviews<br>HU15 Historia éxito |

# [Detalle HU y Mockup](https://github.com/UDFJDC-ModelosProgramacion/MP_202610_G81_E2_Front/wiki/DETALLADO-DE-HISTORIAS)

## Detalle de Historias de Mascotas (Pets)

**Encargado: Sergio Leonardo Moreno Granado**

| Campo                    | Descripción                                                                 |
|--------------------------|-----------------------------------------------------------------------------|
| ID                       | HU06 / HU09                                                                 |
| Nombre                   | Ver detalle                                                                 |
| Resumen                  | Como adoptante quiero ver el detalle completo de una mascota incluyendo su historia médica. |
| Criterios de aceptación  | 1. Se debe retornar toda la información básica de la mascota y del refugio en que se encuentra.<br>2. Se debe adjuntar la lista de vacunas e historia clínica desde la base de datos real (no mocks en memoria).<br>3. Se deben enlistar los IDs de los procesos de adopción asociados para llevar un control. |

| Campo                    | Descripción                                                                 |
|--------------------------|-----------------------------------------------------------------------------|
| ID                       | HU07                                                                        |
| Nombre                   | Crear mascota                                                               |
| Resumen                  | Como refugio quiero registrar una nueva mascota en el sistema para ponerla en adopción. |
| Criterios de aceptación  | 1. Validar que los campos obligatorios (nombre, raza, tamaño, temperamento) vengan correctos en el JSON enviado (JSR-303 `@Valid`).<br>2. Se debe asociar obligatoriamente al ID de un refugio válido.<br>3. Automáticamente se creará con el estado "IN_SHELTER". |

| Campo                    | Descripción                                                                 |
|--------------------------|-----------------------------------------------------------------------------|
| ID                       | HU08                                                                        |
| Nombre                   | Listar mascotas                                                             |
| Resumen                  | Como usuario quiero ver una lista de mascotas disponibles en el sistema.    |
| Criterios de aceptación  | 1. El Listado debe devolver todos los datos con la relación simplificada del refugio (DetailDTO).<br>2. Debe permitir la búsqueda/filtrado opcional por: raza (`breed`), tamaño (`size`) y temperamento (`temperament`). |

---

## Detalle de Historias de Reviews/Extras

**Encargado: Juan David Díaz Páez**

| Campo                    | Descripción                                                                 |
|--------------------------|-----------------------------------------------------------------------------|
| ID                       | HU13                                                                        |
| Nombre                   | Crear reseña                                                                |
| Resumen                  | Como adoptante quiero crear una reseña a una mascota.                       |
| Criterios de aceptación  | 1. Se debe tener una mascota para calificar y una calificación de 1 a 10.<br>2. Para poder calificar se necesita tener un proceso de adopción asociado.<br>3. Se registra la fecha en la que se hizo la reseña y el adoptante que lo hizo. |
| Mockup |<img width="653" height="367" alt="HU13_MP2Front" src="https://github.com/user-attachments/assets/c83dd57d-0774-4b57-bbe9-331f7ec39ca9" />|

| Campo                    | Descripción                                                                 |
|--------------------------|-----------------------------------------------------------------------------|
| ID                       | HU14                                                                        |
| Nombre                   | Revisar reseña                                                              |
| Resumen                  | Como adoptante o refugio quiero listar las reseñas hechas a una mascota.    |
| Criterios de aceptación  | 1. Se debe mostrar una lista de mascotas calificadas las cuales tienen una lista de reseñas hechas con anterioridad con su calificacion promedio.<br>2. Se deben ver todos los datos que puede tener cada reseña: adoptante, mascota, fecha de la reseña y calificación. |
| Mockup |<img width="649" height="365" alt="HU14_MP2Front" src="https://github.com/user-attachments/assets/e7fdbe95-87c8-4a29-a58a-391615e19541" />|

| Campo                   | Contenido                                                                                                             |
|------------------------|--------------------------------------------------------------------------------------------------------------------------|
| ID                     | HU15                                                                                                                     |
| Nombre                 | Historia éxito                                                                                                           |
| Resumen                | Como adoptante o refugio quiero listar las reseñas de una mascota cuyo proceso de adopción haya sido exitoso.                                       |
| Criterios de aceptación | 1. Se debe mostrar una lista de mascotas cuyo proceso de adopción haya terminado de manera satisfactoria.<br>2. Se deben ver todos los datos que puede tener cada reseña: adoptante, mascota, una breve descripción de la reseña y la fecha de final de adopción. |
| Mockup |<img width="656" height="366" alt="HU15_MP2Front" src="https://github.com/user-attachments/assets/b7e5d1fe-9ab4-418f-9580-2ef01079d716" />|