# Usuarios / Auth
**Encargado : Sofía Rivera Fernández**
## HU01
|Elemento | Descripción |
|---------|-------------|
|Nombre de la historia de usuario | Registro de usuario.|
|Resumen de la historia de usuario | Como usuario quiero registrarme para acceder al sistema.|
|Criterios de aceptación |1. El sistema permite ingresar nombre, correo y contraseña. <br>2. El correo debe ser único en el sistema. <br>3. La contraseña debe cumplir una longitud mínima. <br>4. Todos los campos son obligatorios. <br>5. El sistema registra el usuario correctamente. <br>6. Se muestra confirmación de registro exitoso.|
|Mockup|<img width="338" height="514" alt="image" src="https://github.com/user-attachments/assets/cd685886-8328-44d3-b039-96c591ca53d1" /> |

## HU02
|Elemento | Descripción|
|---------|------------|
|Nombre de la historia de usuario | Inicio de sesión.|
|Resumen de la historia de usuario | Como usuario quiero iniciar sesión para acceder a mi cuenta.|
|Criterios de aceptación |1. El usuario puede ingresar correo y contraseña. <br>2. El sistema valida las credenciales. <br>3. Si los datos son correctos, permite el acceso. <br>4. Si los datos son incorrectos, muestra mensaje de error. <br>5. No permite campos vacíos. <br>6. Redirige al usuario al inicio después de ingresar.|
|Mockup|<img width="397" height="523" alt="image" src="https://github.com/user-attachments/assets/b13c2dcb-c2b6-4e8c-beb7-1353720131b5" />|

## HU03
|Elemento | Descripción|
|---------|------------|
|Nombre de la historia de usuario | Editar perfil.|
|Resumen de la historia de usuario | Como usuario quiero editar mi información para mantener mis datos actualizados.|
|Criterios de aceptación |1. El usuario puede visualizar su información actual. <br>2. El usuario puede modificar sus datos personales. <br>3. El sistema guarda los cambios realizados. <br>4. Se validan los campos obligatorios. <br>5. El sistema muestra confirmación al actualizar. <br>6. Los cambios se reflejan correctamente en el perfil.|
|Mockup|<img width="341" height="505" alt="image" src="https://github.com/user-attachments/assets/f94123e0-77b3-49c9-92f6-b90ee7fa5750" />|

# Refugios / Shelters
**Encargado : Karen Johanna Cabezas Herrera**

## HU04
|Elemento | Descripción|
|---------|------------|
|Nombre de la historia de usuario | Crear shelter.|
|Resumen de la historia de usuario | Como shelter quiero registrar mi shelter en el sistema para poder publicar mascotas en adopción.|
|Criterios de aceptación |1. El sistema permite ingresar datos básicos del refugio (nombre, dirección, teléfono, etc.). <br>2. Se validan los datos obligatorios. <br>3. El sistema registra el refugio correctamente en la base de datos. <br>4. Se muestra confirmación de creación exitosa.<br>5. Si los datos son incorrectos o faltan, se muestra un mensaje de error.|
|Mockup|<img width="429" height="748" alt="Captura de pantalla 2026-04-19 a las 10 49 23 a  m" src="https://github.com/user-attachments/assets/da20f664-bd76-47d7-9fb7-c2953887d870" />|
 


## HU05
|Elemento | Descripción|
|---------|------------|
|Nombre de la historia de usuario | Listar shelters.|
|Resumen de la historia de usuario | Como usuario quiero ver la lista de shelters disponibles para explorar opciones de adopción.|
|Criterios de aceptación |1. El sistema muestra una lista de todos los refugios registrados. <br>2. Se muestra información básica de cada refugio en la lista. <br>3. Si no hay refugios registrados, se muestra un mensaje indicando que no hay resultados. <br>4. La lista se visualiza de forma clara y ordenada.|
|Mockup| <img width="422" height="308" alt="Captura de pantalla 2026-04-19 a las 10 49 40 a  m" src="https://github.com/user-attachments/assets/f125b1aa-f8ab-41c2-be37-0d66caf83bb1" />|

## HU06
|Elemento | Descripción|
|---------|------------|
|Nombre de la historia de usuario | Ver detalle de shelter.|
|Resumen de la historia de usuario | Como usuario quiero ver la información detallada de un shelter para conocer sus mascotas y datos de contacto.|
|Criterios de aceptación |1. Al seleccionar un refugio, el sistema muestra sus datos de contacto y ubicación detalladamente. <br>2. Se muestra la lista de mascotas disponibles para adopción en dicho refugio. <br>3. Si el refugio no existe, se maneja el error adecuadamente. <br>4. La navegación desde la lista al detalle es fluida.|
|Mockup|<img width="427" height="492" alt="Captura de pantalla 2026-04-19 a las 11 18 15 a  m" src="https://github.com/user-attachments/assets/afdb9c6e-a70c-44a4-a23d-4c4e18f8a541" />|

# Mascotas / Pets
**Encargado : Sergio Leonardo Moreno Granado**

## HU07
|Elemento | Descripción|
|---------|------------|
|Nombre de la historia de usuario | Crear mascota.|
|Resumen de la historia de usuario | Como refugio quiero registrar una nueva mascota en el sistema para ponerla en adopción.|
|Criterios de aceptación |1. Validar que los campos obligatorios (nombre, raza, sexo, tamaño, temperamento, foto) vengan correctos en el JSON enviado (JSR-303 `@Valid`).<br>2. Se debe asociar obligatoriamente al ID de un refugio válido.<br>3. Automáticamente se creará con el estado "IN_SHELTER".|
|Mockup| <img alt="image" src="https://github.com/user-attachments/assets/93af6def-c995-415c-a885-27b00aef8672" /> |

## HU08
|Elemento | Descripción|
|---------|------------|
|Nombre de la historia de usuario | Listar mascotas.|
|Resumen de la historia de usuario | Como usuario quiero ver una lista de mascotas disponibles en el sistema.|
|Criterios de aceptación |1. El listado debe devolver todos los datos con la relación simplificada del refugio (DetailDTO).<br>2. Debe permitir la búsqueda/filtrado opcional por: raza (`breed`), tamaño (`size`) y temperamento (`temperament`).|
|Mockup| <img alt="image" src="https://github.com/user-attachments/assets/7b5b2f3e-4cf9-4162-a4f2-03c3fe6c7919" /> |

## HU09
|Elemento | Descripción|
|---------|------------|
|Nombre de la historia de usuario | Ver detalle de mascota.|
|Resumen de la historia de usuario | Como adoptante quiero ver el detalle completo de una mascota incluyendo su historia médica.|
|Criterios de aceptación |1. Se debe retornar toda la información básica de la mascota y del refugio en que se encuentra.<br>2. Se debe adjuntar la lista de vacunas e historia clínica desde la base de datos real (no mocks en memoria).<br>3. Se deben enlistar los IDs de los procesos de adopción asociados para llevar un control.|
|Mockup| <img alt="image" src="https://github.com/user-attachments/assets/86777a87-5e8b-41e7-8c18-652087e1e0e5" /> |

# Adopciones
**Encargado : Anderson Danilo Bonilla Martínez**

## HU10
|Elemento | Descripción|
|---------|------------|
|Nombre de la historia de usuario | Solicitar adopción.|
|Resumen de la historia de usuario | Como adoptante quiero solicitar la adopción de una mascota para iniciar formalmente el proceso de adopción.|
|Criterios de aceptación |1. El sistema permite seleccionar una mascota disponible para adopción.<br>2. El sistema muestra un formulario para registrar la solicitud de adopción.<br>3. No se permite enviar la solicitud si no hay una mascota seleccionada.<br>4. La solicitud queda asociada al adoptante que la realiza.<br>5. La solicitud queda registrada con un estado inicial en el sistema.<br>6. Se muestra confirmación cuando la solicitud se registra correctamente.|
|Mockup|<img alt="Captura de pantalla 2026-04-19 011702" src="https://github.com/user-attachments/assets/e4b76a6b-ff42-4d95-a84f-995598691e43" /> |

## HU11
|Elemento | Descripción|
|---------|------------|
|Nombre de la historia de usuario | Aprobar o rechazar solicitud de adopción.|
|Resumen de la historia de usuario | Como shelter quiero aprobar o rechazar una solicitud de adopción para gestionar de forma segura y ordenada la entrega de una mascota.|
|Criterios de aceptación |1. El sistema muestra al shelter la lista de solicitudes pendientes.<br>2. Se puede visualizar la información básica del adoptante y de la mascota asociada a la solicitud.<br>3. El shelter puede aprobar una solicitud pendiente.<br>4. El shelter puede rechazar una solicitud pendiente.<br>5. El sistema actualiza el estado de la solicitud según la decisión tomada.<br>6. Se muestra confirmación cuando la solicitud es aprobada o rechazada correctamente.|
|Mockup|<img alt="Captura de pantalla 2026-04-19 013121" src="https://github.com/user-attachments/assets/bef287a8-98fc-4b3a-a28d-441d2fbc18b7" />|

## HU12
|Elemento | Descripción|
|---------|------------|
|Nombre de la historia de usuario | Ver estado de solicitud de adopción.|
|Resumen de la historia de usuario | Como adoptante quiero consultar el estado de mi solicitud de adopción para conocer el avance del proceso.|
|Criterios de aceptación |1. El sistema muestra al adoptante la lista de sus solicitudes de adopción.<br>2. Cada solicitud muestra la mascota asociada y la fecha de registro.<br>3. El sistema muestra el estado actual de cada solicitud.<br>4. El adoptante puede ver el detalle de una solicitud específica.<br>5. Solo se muestran las solicitudes del adoptante autenticado.<br>6. Si no existen solicitudes registradas, el sistema muestra un mensaje informativo.|
|Mockup|<img alt="Captura de pantalla 2026-04-19 012628" src="https://github.com/user-attachments/assets/f8bfdd4d-2c90-4840-9331-1292175bc578" />|

# Reviews / Extras
**Encargado : Juan David Díaz Páez**

## HU13
|Elemento | Descripción|
|---------|------------|
|Nombre de la historia de usuario | Crear reseña.|
|Resumen de la historia de usuario | Como adoptante quiero crear una reseña a una mascota.|
|Criterios de aceptación |1. Se debe tener una mascota para calificar y una calificación de 1 a 10.<br>2. Para poder calificar se necesita tener un proceso de adopción asociado.<br>3. Se registra la fecha en la que se hizo la reseña y el adoptante que lo hizo.|
|Mockup| <br><img alt="image" src="https://github.com/user-attachments/assets/ea2e0ef2-283e-45a2-aec0-1e2f15f0cdf7" /> </br>
<br> <img alt="image" src="https://github.com/user-attachments/assets/bda99e8e-4670-42d9-a451-1bc788243a54" /> </br> |

## HU14
|Elemento | Descripción|
|---------|------------|
|Nombre de la historia de usuario | Revisar reseña.|
|Resumen de la historia de usuario | Como adoptante o refugio quiero listar las reseñas hechas a una mascota.|
|Criterios de aceptación |1. Se debe mostrar una lista de mascotas calificadas las cuales tienen una lista de reseñas hechas con anterioridad con su calificación promedio.<br>2. Se deben ver todos los datos que puede tener cada reseña: adoptante, mascota, fecha de la reseña y calificación.|
|Mockup| <img alt="image" src="https://github.com/user-attachments/assets/5080ee48-d963-40d6-aa67-9110341ecf2e" /> |

## HU15
|Elemento | Descripción|
|---------|------------|
|Nombre de la historia de usuario | Historia de éxito.|
|Resumen de la historia de usuario | Como adoptante o refugio quiero listar las reseñas de una mascota cuyo proceso de adopción haya sido exitoso.|
|Criterios de aceptación |1. Se debe mostrar una lista de mascotas cuyo proceso de adopción haya terminado de manera satisfactoria.<br>2. Se deben ver todos los datos que puede tener cada reseña: adoptante, mascota, una breve descripción de la reseña y la fecha de final de adopción.|
|Mockup| <img alt="image" src="https://github.com/user-attachments/assets/41c5f0eb-934e-4048-ba79-26c429e02738" /> |

# Veterinarios / Clínica
**Encargado : Sofía Rivera Fernández**

## HU16
|Elemento | Descripción|
|---------|------------|
|Nombre de la historia de usuario | Registrar veterinario.|
|Resumen de la historia de usuario | Como administrador de refugio quiero registrar un veterinario en el sistema para asociarlo a los procesos médicos de las mascotas.|
|Criterios de aceptación |1. El sistema permite ingresar los datos básicos del veterinario y su número de licencia.<br>2. Se puede asociar el veterinario a un refugio específico y definir sus especialidades.<br>3. El sistema valida que la información requerida esté presente y guarda el registro.<br>4. Se muestra un indicativo de registro exitoso.|
|Mockup| <img width="657" height="515" alt="image" src="https://github.com/user-attachments/assets/b669c1d4-3368-4e72-9fa8-6c314212c9f3" /><img width="598" height="515" alt="image" src="https://github.com/user-attachments/assets/8a4b0f6d-692b-4387-a4e3-8769eecb3360" /> |

## HU17
|Elemento | Descripción|
|---------|------------|
|Nombre de la historia de usuario | Listar veterinarios.|
|Resumen de la historia de usuario | Como usuario quiero listar los veterinarios registrados, filtrando por especialidad o refugio, para ver la disponibilidad clínica.|
|Criterios de aceptación |1. El sistema lista todos los veterinarios con su información principal.<br>2. Permite el filtrado por `speciality` o por el ID del `shelter`.<br>3. Se visualiza de manera clara la licencia y medios de contacto.|
|Mockup|_**Visulización general**_<br> <img width="564" height="265" alt="image" src="https://github.com/user-attachments/assets/c9be0bf9-3cda-4158-bd70-2c28236520f0" /><br>**Filtros**<br><img width="407" height="308" alt="image" src="https://github.com/user-attachments/assets/ba0bb9a8-ce91-474b-84b2-c5c9151ee176" /><img width="407" height="308" alt="image" src="https://github.com/user-attachments/assets/ed043f78-5517-4441-afe3-1fa3d70c2ab6" />|

## HU18
|Elemento | Descripción|
|---------|------------|
|Nombre de la historia de usuario | Ver detalle de veterinario.|
|Resumen de la historia de usuario | Como usuario quiero ver el detalle de un veterinario, incluyendo su número de licencia y agenda, para evaluar su disponibilidad.|
|Criterios de aceptación |1. Al seleccionar un veterinario, el sistema despliega toda su información personal, de contacto y especialidades.<br>2. Se muestra el horario de disponibilidad (`availabilitySchedule`).<br>3. Muestra correctamente si pertenece a algún refugio.|
|Mockup| <img width="747" height="499" alt="image" src="https://github.com/user-attachments/assets/88152f4b-1a30-4a07-ad9c-a4970730f0b9" /><img width="754" height="247" alt="image" src="https://github.com/user-attachments/assets/e00d3a30-e2ef-442d-b062-34a433500d16" />|

# Historial Médico / Eventos
**Encargado : Karen Johanna Cabezas Herrera**

## HU19
|Elemento | Descripción|
|---------|------------|
|Nombre de la historia de usuario | Consultar historia médica.|
|Resumen de la historia de usuario | Como usuario quiero consultar la historia médica de una mascota, incluyendo vacunas y procedimientos, para conocer su estado de salud.|
|Criterios de aceptación |1. Al consultar la mascota, se debe visualizar su historial clínico en orden cronológico.<br>2. El sistema debe listar todas las vacunas, medicamentos, procedimientos e infecciones asociadas a la mascota.<br>3. Solo usuarios autorizados (adoptantes de la mascota o refugio/veterinarios) pueden ver la historia clínica detallada.|
|Mockup| <img alt="image" src="https://github.com/user-attachments/assets/43bc11cd-023f-4b91-b063-9ffda54b2c69" /> |

## HU20
|Elemento | Descripción|
|---------|------------|
|Nombre de la historia de usuario | Registrar evento médico.|
|Resumen de la historia de usuario | Como veterinario quiero registrar eventos médicos (infecciones, medicamentos, vacunas) en el historial de una mascota para mantener el control sanitario al día.|
|Criterios de aceptación |1. El sistema permite seleccionar el tipo de evento médico (infección, medicamento, procedimiento, vacuna).<br>2. El veterinario puede agregar observaciones, fechas de inicio/fin y un archivo adjunto si es necesario.<br>3. El evento queda permanentemente asociado al historial de la mascota.<br>4. Se muestra un mensaje de éxito tras guardar.|
|Mockup| <img alt="image" src="https://github.com/user-attachments/assets/8fb1c753-598a-4f8d-afe4-daea60ce533b" /> 
<img alt="image" src="https://github.com/user-attachments/assets/ee39b45e-94db-4361-b7ec-a891e2d854d2" /> |

# Procesos de Adopción Extendidos
**Encargado : Sergio Leonardo Moreno Granado**

## HU21
|Elemento | Descripción|
|---------|------------|
|Nombre de la historia de usuario | Periodo de convivencia preliminar.|
|Resumen de la historia de usuario | Como adoptante o refugio quiero registrar y gestionar un periodo de convivencia de prueba antes de formalizar la adopción.|
|Criterios de aceptación |1. El refugio puede iniciar un periodo de "Trial Cohabitation" definiendo una fecha de inicio y fin.<br>2. El estado del proceso de adopción cambia a "EN_PRUEBA".<br>3. Al terminar el periodo, el refugio o el adoptante puede registrar observaciones.<br>4. Basado en el registro, el refugio podrá confirmar la adopción final o revertirla.|
|Mockup| <img alt="image" src="https://github.com/user-attachments/assets/d4d13dea-48fa-41d1-abcf-4c04a6197a26" />|

## HU22
|Elemento | Descripción|
|---------|------------|
|Nombre de la historia de usuario | Registrar devolución de mascota.|
|Resumen de la historia de usuario | Como refugio quiero registrar la devolución de una mascota adoptada documentando los motivos para actualizar su estado en el sistema.|
|Criterios de aceptación |1. El sistema permite registrar una devolución indicando la adopción previa, fecha de la devolución y observaciones correspondientes.<br>2. El estado de la mascota automáticamente vuelve a ser "EN_REFUGIO".<br>3. Se mantiene el historial de la adopción fallida asociado a la mascota para referencia futura.<br>4. Cierre formal e inhabilitación temporal del usuario si aplica según reglas de negocio.|
|Mockup| <img alt="image" src="https://github.com/user-attachments/assets/e8c101bb-cde6-4a0f-b020-097a379a182d" /> |

# Comunicación y Alertas
**Encargado : Anderson Danilo Bonilla Martínez**

## HU23
|Elemento | Descripción|
|---------|------------|
|Nombre de la historia de usuario | Sistema de Mensajes directos.|
|Resumen de la historia de usuario | Como adoptante o refugio quiero enviar y recibir mensajes directos sobre una mascota o proceso para facilitar la comunicación.|
|Criterios de aceptación |1. Sistema de chat integrado donde el adoptante y el refugio puedan intercambiar mensajes.<br>2. Solo pueden enviarse mensajes si existe una solicitud de adopción activa entre ambas partes.<br>3. Los mensajes quedan registrados con fecha y remitente.<br>4. Se notifica a la otra parte cuando llega un mensaje nuevo.|
|Mockup| <img alt="image" src="https://github.com/user-attachments/assets/0f84c9f8-3650-4e92-a9bf-f61761df8af7" /> |

## HU24
|Elemento | Descripción|
|---------|------------|
|Nombre de la historia de usuario | Sistema de Notificaciones.|
|Resumen de la historia de usuario | Como usuario quiero recibir notificaciones del sistema sobre actualizaciones en mis procesos, mensajes y alertas importantes.|
|Criterios de aceptación |1. El sistema genera notificaciones automáticas al cambiar el estado de una petición de adopción.<br>2. El usuario podrá visualizar un listado de notificaciones recibidas en orden cronológico inverso.<br>3. El sistema permite marcar las notificaciones individuales o masivas como "Leídas".<br>4. El usuario no puede alterar o crear notificaciones falsas.|
|Mockup| <img alt="image" src="https://github.com/user-attachments/assets/7d61e0f6-da86-4343-b981-abc765354fad" /> |

# Multimedia de Refugios
**Encargado : Juan David Díaz Páez**

## HU25
|Elemento | Descripción|
|---------|------------|
|Nombre de la historia de usuario | Galería y documentos del refugio.|
|Resumen de la historia de usuario | Como refugio quiero subir y administrar imágenes o videos de mis instalaciones para brindar mayor confianza visual a los adoptantes.|
|Criterios de aceptación |1. Permite, desde la vista de administración del refugio, cargar múltiples archivos de medios (Shelter Media).<br>2. Los medios se asocian al ID del refugio correspondiente.<br>3. Los visitantes pueden ver esta multimedia como una galería en el detalle del refugio (HU06).<br>4. El administrador del refugio puede eliminar cualquier elemento de su galería en caso de ya no ser pertinente.|
|Mockup| <img alt="image" src="https://github.com/user-attachments/assets/d2e57424-ef6f-477e-8ec1-f56a4c2468f1" />|