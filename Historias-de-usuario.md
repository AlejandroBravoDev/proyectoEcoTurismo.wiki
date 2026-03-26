## Historias de usuario

### Usuario / Turista

| ID | Historia de Usuario | Criterios de Aceptación |
|----|---------------------|-------------------------|
| HU-01 | Como turista quiero registrarme en la plataforma para acceder a las funcionalidades del sistema. | **Dado** que el usuario no está registrado, **cuando** ingresa sus datos correctamente, **entonces** el sistema crea su cuenta exitosamente. |
| HU-02 | Como turista quiero iniciar sesión para acceder a mi cuenta de forma segura. | **Dado** que el usuario está registrado, **cuando** ingresa credenciales válidas, **entonces** accede al sistema. |
| HU-03 | Como turista quiero consultar los lugares ecoturísticos disponibles para conocer opciones de turismo sostenible en Risaralda. | **Dado** que el usuario está en la plataforma, **cuando** accede a la sección de lugares, **entonces** visualiza la lista de lugares ecoturísticos. |
| HU-04 | Como turista quiero consultar hospedajes ecoturísticos para planear mi estadía de manera responsable. | **Dado** que el usuario navega en la plataforma, **cuando** accede a hospedajes, **entonces** visualiza las opciones disponibles. |
| HU-05 | Como turista quiero ver las actividades ecoturísticas disponibles para elegir experiencias acordes a mis intereses. | **Dado** que el usuario accede a la sección de actividades, **cuando** consulta el listado, **entonces** visualiza las actividades disponibles. |
| HU-06 | Como turista quiero filtrar los lugares y actividades por municipio para encontrar opciones específicas dentro de Risaralda. | **Dado** que el usuario está en la sección de búsqueda, **cuando** selecciona un municipio, **entonces** el sistema muestra resultados filtrados. |
| HU-07 | Como turista quiero ver información detallada de cada lugar u hospedaje para tomar mejores decisiones. | **Dado** que el usuario selecciona un lugar, **cuando** accede al detalle, **entonces** visualiza la información completa. |
| HU-08 | Como turista quiero dejar comentarios y reseñas en los lugares y hospedajes que visité para compartir mi experiencia. | **Dado** que el usuario está autenticado, **cuando** ingresa a un lugar y envía su comentario, **entonces** el sistema guarda y muestra la reseña. |
| HU-09 | Como turista quiero guardar lugares en mis favoritos para acceder a ellos fácilmente después. | **Dado** que el usuario está autenticado, **cuando** marca un lugar como favorito, **entonces** el sistema lo agrega a su lista de favoritos. |
| HU-10 | Como turista quiero cerrar sesión para proteger mi información personal. | **Dado** que el usuario ha iniciado sesión, **cuando** selecciona cerrar sesión, **entonces** el sistema finaliza la sesión correctamente. |

---

### Administrador

| ID | Historia de Usuario | Criterios de Aceptación |
|----|---------------------|-------------------------|
| HU-11 | Como administrador quiero iniciar sesión para gestionar la plataforma de forma segura. | **Dado** que el administrador está registrado, **cuando** ingresa credenciales válidas, **entonces** accede al panel administrativo. |
| HU-12 | Como administrador quiero administrar los usuarios del sistema para controlar el acceso a la plataforma. | **Dado** que el administrador accede al módulo de usuarios, **cuando** gestiona los registros, **entonces** puede crear, editar o eliminar usuarios. |
| HU-13 | Como administrador quiero registrar nuevos lugares ecoturísticos para ampliar la oferta turística. | **Dado** que el administrador está en el panel, **cuando** registra un nuevo lugar, **entonces** el sistema guarda la información. |
| HU-14 | Como administrador quiero editar o eliminar lugares ecoturísticos para mantener la información actualizada. | **Dado** que existen lugares registrados, **cuando** el administrador edita o elimina uno, **entonces** el sistema actualiza la información. |
| HU-15 | Como administrador quiero registrar, editar y eliminar hospedajes ecoturísticos para ofrecer información confiable a los usuarios. | **Dado** que el administrador accede a la sección de hospedajes, **cuando** gestiona los registros, **entonces** el sistema actualiza los datos. |
| HU-16 | Como administrador quiero administrar todo el contenido del sistema para mantener la plataforma organizada y actualizada. | **Dado** que el administrador accede al sistema, **cuando** gestiona el contenido, **entonces** la información se mantiene actualizada correctamente. |

---