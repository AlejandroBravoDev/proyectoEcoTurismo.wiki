## API

### Descripción general

La API de EcoTurismoRisaralda es el canal de comunicación entre el frontend (React) y el backend (Laravel). Está construida siguiendo los principios **REST** y retorna datos en formato **JSON**.

- **Tipo:** API REST
- **Protocolo:** HTTP / HTTPS
- **Formato de datos:** JSON
- **Base URL (local):** `http://127.0.0.1:8000/api`
- **Base URL (producción):** `https://ecoturismorisaralda.alejandrobravo.xyz/api`

---

### Autenticación

El sistema usa autenticación basada en tokens (Laravel Sanctum / Passport). Las rutas protegidas requieren enviar el token en el encabezado de la solicitud:

```http
Authorization: Bearer {token}
```

---

### Endpoints principales

#### Autenticación

| Método | Endpoint | Descripción | Auth requerida |
|--------|----------|-------------|----------------|
| `POST` | `/api/register` | Registro de un nuevo usuario | No |
| `POST` | `/api/login` | Inicio de sesión | No |
| `POST` | `/api/logout` | Cierre de sesión | Sí |

**Ejemplo — Login:**

```http
POST /api/login
Content-Type: application/json

{
  "email": "usuario@correo.com",
  "password": "contraseña123"
}
```

**Respuesta exitosa:**

```json
{
  "token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJSUzI1NiJ9...",
  "user": {
    "id": 1,
    "name": "Juan Pérez",
    "email": "usuario@correo.com",
    "role": "user"
  }
}
```

---

#### Lugares ecoturísticos

| Método | Endpoint | Descripción | Auth requerida |
|--------|----------|-------------|----------------|
| `GET` | `/api/lugares` | Lista todos los lugares | No |
| `GET` | `/api/lugares/{id}` | Detalle de un lugar | No |
| `POST` | `/api/lugares` | Crea un nuevo lugar | Sí (Admin) |
| `PUT` | `/api/lugares/{id}` | Actualiza un lugar | Sí (Admin) |
| `DELETE` | `/api/lugares/{id}` | Elimina un lugar | Sí (Admin) |

**Ejemplo — Obtener todos los lugares:**

```http
GET /api/lugares
```

**Respuesta:**

```json
[
  {
    "id": 1,
    "nombre": "Santuario de Fauna y Flora Otún Quimbaya",
    "municipio": "Pereira",
    "descripcion": "Reserva natural con gran biodiversidad...",
    "imagen": "otun_quimbaya.jpg"
  }
]
```

---

#### Hospedajes ecoturísticos

| Método | Endpoint | Descripción | Auth requerida |
|--------|----------|-------------|----------------|
| `GET` | `/api/hospedajes` | Lista todos los hospedajes | No |
| `GET` | `/api/hospedajes/{id}` | Detalle de un hospedaje | No |
| `POST` | `/api/hospedajes` | Crea un hospedaje | Sí (Admin) |
| `PUT` | `/api/hospedajes/{id}` | Actualiza un hospedaje | Sí (Admin) |
| `DELETE` | `/api/hospedajes/{id}` | Elimina un hospedaje | Sí (Admin) |

---

#### Usuarios (Admin)

| Método | Endpoint | Descripción | Auth requerida |
|--------|----------|-------------|----------------|
| `GET` | `/api/usuarios` | Lista todos los usuarios | Sí (Admin) |
| `PUT` | `/api/usuarios/{id}` | Actualiza un usuario | Sí (Admin) |
| `DELETE` | `/api/usuarios/{id}` | Elimina un usuario | Sí (Admin) |

---

### Seguridad de la API

- Las rutas administrativas están protegidas por middleware de rol.
- Los tokens expiran tras un tiempo definido en la configuración.
- Las solicitudes son validadas en el backend antes de procesarse.

---

### Códigos de respuesta HTTP

| Código | Significado |
|--------|-------------|
| `200` | Solicitud exitosa |
| `201` | Recurso creado exitosamente |
| `400` | Solicitud incorrecta |
| `401` | No autenticado |
| `403` | No autorizado |
| `404` | Recurso no encontrado |
| `500` | Error interno del servidor |

---
