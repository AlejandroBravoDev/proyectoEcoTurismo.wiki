## Pruebas

### Tipos de pruebas realizadas

#### Pruebas funcionales

Se verificó que cada funcionalidad del sistema cumpliera con los criterios de aceptación definidos en las historias de usuario, incluyendo:

- Registro e inicio de sesión de usuarios.
- Consulta de lugares ecoturísticos y hospedajes.
- Filtrado por municipio.
- Gestión de contenido por parte del administrador (CRUD).
- Sistema de comentarios y favoritos.

#### Pruebas manuales

Las pruebas fueron ejecutadas de forma manual, simulando el flujo real de uso por parte de los diferentes roles del sistema (turista y administrador).

---

### Casos de prueba

| ID | Funcionalidad | Entrada | Resultado esperado | Resultado obtenido |
|----|---------------|---------|--------------------|--------------------|
| CP-01 | Registro de usuario | Datos válidos | Cuenta creada exitosamente | ✅ Correcto |
| CP-02 | Inicio de sesión | Credenciales válidas | Acceso al sistema | ✅ Correcto |
| CP-03 | Inicio de sesión | Credenciales incorrectas | Mensaje de error | ✅ Correcto |
| CP-04 | Consulta de lugares | — | Listado de lugares visible | ✅ Correcto |
| CP-05 | Filtrar por municipio | Municipio seleccionado | Resultados filtrados | ✅ Correcto |
| CP-06 | Crear lugar (Admin) | Datos válidos | Lugar registrado | ✅ Correcto |
| CP-07 | Eliminar lugar (Admin) | ID válido | Lugar eliminado | ✅ Correcto |
| CP-08 | Comentar en un lugar | Usuario autenticado + texto | Comentario publicado | ✅ Correcto |
| CP-09 | Agregar a favoritos | Usuario autenticado | Lugar en favoritos | ✅ Correcto |
| CP-10 | Cerrar sesión | — | Sesión finalizada | ✅ Correcto |

---

### Resultados generales

- Las funcionalidades principales del sistema respondieron correctamente en todos los casos probados.
- Se identificaron y corrigieron errores durante el proceso de desarrollo antes de la entrega final.
- El sistema cumple con los requisitos definidos para el proyecto formativo.

---
