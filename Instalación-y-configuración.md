## Instalación y configuración

> Esta guía es para ejecución **local** en ambiente de desarrollo. El proyecto ya se encuentra desplegado en producción en [https://ecoturismorisaralda.alejandrobravo.xyz](https://ecoturismorisaralda.alejandrobravo.xyz).

---

### Requisitos previos

Antes de comenzar, asegúrese de tener instalado en su equipo:

| Herramienta | Versión recomendada |
|-------------|---------------------|
| PHP | >= 8.2 |
| Composer | >= 2.x |
| Node.js | >= 18.x |
| npm | >= 9.x |
| MySQL | >= 8.x |

---

### 1. Clonar los repositorios

El proyecto está dividido en dos repositorios independientes. Clónelos en su equipo local:

```bash
# Clonar el backend
git clone [https://github.com/AlejandroBravoDev/ecoturismo-backend.git]

# Clonar el frontend
git clone [https://github.com/AlejandroBravoDev/ecoturismo-frontend.git]
```

---

### 2. Configuración del Backend (Laravel)

#### 2.1 Instalar dependencias

```bash
cd backend
composer install
```

#### 2.2 Configurar el entorno

Copie el archivo de ejemplo y genere la clave de la aplicación:

```bash
cp .env.example .env
php artisan key:generate
```

#### 2.3 Configurar el archivo `.env`

Abra el archivo `.env` y configure las variables de base de datos:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=ecoturismo
DB_USERNAME=root
DB_PASSWORD=su_contraseña
```

> También configure la URL del frontend en `FRONTEND_URL` y la URL de la API en `APP_URL` si es necesario.

#### 2.4 Ejecutar las migraciones

```bash
php artisan migrate
```

Si el proyecto incluye datos de ejemplo (seeders):

```bash
php artisan
```

#### 2.5 Iniciar el servidor backend

```bash
php artisan serve
```

El backend estará disponible en: `http://127.0.0.1:8000`

---

### 3. Configuración del Frontend (React)

#### 3.1 Instalar dependencias

```bash
cd frontend
npm install
```

> `npm install` solo se ejecuta:
> - La primera vez que se clona el proyecto.
> - Cuando se eliminan las carpetas `node_modules`.
> - Cuando se agregan nuevas dependencias al proyecto.

#### 3.2 Configurar el entorno

Si el proyecto incluye un archivo `.env`, configúrelo con la URL del backend:

```env
VITE_API_URL=http://127.0.0.1:8000/api
```

#### 3.3 Iniciar el servidor frontend

```bash
npm run dev
```

El frontend estará disponible en: `http://localhost:5173`

---

### 4. Flujo de ejecución correcto

Para que el sistema funcione correctamente, deben estar activos **dos servidores simultáneamente** en terminales separadas:

```
Terminal 1 (Backend)          Terminal 2 (Frontend)
─────────────────────         ──────────────────────
cd backend                    cd frontend
php artisan serve             npm run dev

→ http://127.0.0.1:8000       → http://localhost:5173
```

**Orden recomendado:**

1. Iniciar el servidor del backend.
2. Iniciar el servidor del frontend.
3. Abrir `http://localhost:5173` en el navegador.

---

### 5. Consideraciones importantes

- Si alguno de los dos servidores se detiene, el sistema no funcionará correctamente.
- Si aparecen errores de dependencias, verifique que haya ejecutado `composer install` y `npm install`.
- Si la base de datos no conecta, revise las variables `DB_*` en el archivo `.env` del backend.
- En producción, el sistema ya está disponible en [https://ecoturismorisaralda.alejandrobravo.xyz](https://ecoturismorisaralda.alejandrobravo.xyz) — no es necesario ningún proceso de instalación para acceder a él.

---