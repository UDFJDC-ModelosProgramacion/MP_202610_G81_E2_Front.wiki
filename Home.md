## [Definicion HU](https://github.com/UDFJDC-ModelosProgramacion/MP_202610_G81_E2_Front/wiki/DEFINICION-DE-LA-HISTORIAS-DE-USUARIO)

| Persona   | Módulo         | Historias de Usuario                                      |
|-----------|----------------|------------------------------------------------------------|
| Sofia Rivera Fernandez  | Usuarios/Auth  | HU01 Registro<br>HU02 Login<br>HU03 Editar perfil          |
| Karen Johanna Cabezas Herrera | Shelters       | HU04 Crear shelter<br>HU05 Listar shelters                |
| Sergio Leonardo Moreno Granado | Pets           | HU06 Ver detalle<br>HU07 Crear mascota<br>HU08 Listar mascotas<br>HU09 Ver detalle |
| Anderson Danilo Bonilla Martinez | Adopciones     | HU10 Solicitar<br>HU11 Aprobar/Rechazar<br>HU12 Ver estado |
| Juan David Diaz Paez | Reviews/Extras | HU13 Crear review<br>HU14 Ver reviews<br>HU15 Historia éxito |

## [Detalle HU y Mockup](https://github.com/UDFJDC-ModelosProgramacion/MP_202610_G81_E2_Front/wiki/DETALLADO-DE-HISTORIAS)
| Campo                    | Descripción                                                                 |
|--------------------------|-----------------------------------------------------------------------------|
| ID                       | HU13                                                                        |
| Nombre                   | Crear reseña                                                                |
| Resumen                  | Como adoptante quiero crear una reseña a una mascota.                       |
| Criterios de aceptación  | 1. Se debe tener una mascota para calificar y una calificación de 1 a 10.<br>2. Para poder calificar se necesita tener un proceso de adopción asociado.<br>3. Se registra la fecha en la que se hizo la reseña y el adoptante que lo hizo. |

| Campo                    | Descripción                                                                 |
|--------------------------|-----------------------------------------------------------------------------|
| ID                       | HU14                                                                        |
| Nombre                   | Revisar reseña                                                              |
| Resumen                  | Como adoptante o refugio quiero listar las reseñas hechas a una mascota.    |
| Criterios de aceptación  | 1. Se debe mostrar una lista de mascotas calificadas las cuales tienen una lista de reseñas hechas con anterioridad con su calificacion promedio.<br>2. Se deben ver todos los datos que puede tener cada reseña: adoptante, mascota, fecha de la reseña y calificación. |

| Campo                   | Contenido                                                                                                                                              |
|------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------|
| ID                     | HU15                                                                                                                                                   |
| Nombre                 | Historia éxito                                                                                                                                        |
| Resumen                | Como adoptante o refugio quiero listar las reseñas de una mascota cuyo proceso de adopción haya sido exitoso.                                       |
| Criterios de aceptación | 1. Se debe mostrar una lista de mascotas cuyo proceso de adopcion haya terminado de manera satisfactoria.<br>2. Se deben ver todos los datos que puede tener cada reseña: adoptante, mascota, una breve descripción de la reseña y la fecha de final de adopción. |