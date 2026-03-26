## Monitoreo y métricas

### Monitoreo del sistema

Durante el desarrollo y las pruebas del proyecto, se realizó un monitoreo básico del comportamiento del sistema para garantizar su estabilidad. Este monitoreo incluyó:

- Verificación del correcto acceso y navegación en la plataforma.
- Revisión de las respuestas de la API entre el frontend y el backend.
- Detección y corrección de errores durante la ejecución del sistema.
- Validación del funcionamiento correcto en el entorno de producción desplegado.

---

### Métricas evaluadas

| Métrica | Descripción |
|---------|-------------|
| Disponibilidad | La plataforma es accesible desde el navegador sin interrupciones. |
| Tiempo de respuesta | Las solicitudes a la API responden en tiempos aceptables para uso académico. |
| Corrección funcional | Las funcionalidades principales operan según los criterios de aceptación definidos. |
| Estabilidad | El sistema no presenta caídas inesperadas durante su uso normal. |

---

### Herramientas utilizadas

- **Navegador web** — para pruebas manuales de la interfaz.
- **Postman / Thunder Client** — para pruebas de los endpoints de la API.
- **Consola del navegador** — para revisión de errores en el frontend.
- **Logs de Laravel** (`storage/logs/laravel.log`) — para seguimiento de errores en el backend.

Para revisar los logs del backend en tiempo real:

```bash
tail -f storage/logs/laravel.log
```

---

### Alcance del monitoreo

El monitoreo se realizó de manera básica y manual, acorde al alcance del proyecto formativo. En un entorno de producción profesional, se recomienda implementar herramientas especializadas como **Laravel Telescope**, **Sentry** o servicios de monitoreo en la nube para obtener métricas más detalladas y alertas automáticas.

---