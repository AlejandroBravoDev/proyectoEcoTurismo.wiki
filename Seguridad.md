## Seguridad

### Autenticación y control de acceso

El sistema implementa **autenticación basada en tokens** (Laravel Sanctum), lo que permite identificar de forma segura a cada usuario y controlar su acceso según el rol asignado.

| Rol | Permisos |
|-----|----------|
| Administrador | Acceso completo al sistema y panel de administración |
| Usuario | Acceso a consulta, comentarios y favoritos |
| No autenticado | Solo lectura de información pública |

---

### Protección de rutas

Las rutas administrativas están protegidas mediante **middleware de rol** en el backend:

```php
// Ejemplo de ruta protegida en Laravel
Route::middleware(['auth:sanctum', 'role:admin'])->group(function () {
    Route::post('/lugares', [LugarController::class, 'store']);
    Route::put('/lugares/{id}', [LugarController::class, 'update']);
    Route::delete('/lugares/{id}', [LugarController::class, 'destroy']);
});
```

---

### Buenas prácticas implementadas

- **Validación de datos** en el backend antes de procesar cualquier solicitud.
- **Restricción de acceso** a funcionalidades administrativas por rol.
- **Tokens de autenticación** con expiración definida.
- **Hashing de contraseñas** con bcrypt (implementado por defecto en Laravel).
- **Variables de entorno** para credenciales y configuración sensible (archivo `.env`, no versionado).

Ejemplo de validación de datos en Laravel:

```php
$request->validate([
    'nombre'    => 'required|string',
    'municipio' => 'required|string',
    'descripcion' => 'required|string',
]);
```

---

### Limitaciones de seguridad

Dado el carácter académico del proyecto, algunas medidas avanzadas de seguridad no fueron implementadas en esta versión, como:

- Protección avanzada contra ataques de fuerza bruta.
- Implementación de HTTPS en ambiente local (disponible en producción).
- Auditoría y registro detallado de acciones del sistema.

Estas mejoras pueden ser consideradas en versiones futuras del proyecto.

---
