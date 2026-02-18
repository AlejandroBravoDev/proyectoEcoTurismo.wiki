# Instalación y Ejecución del Proyecto
## Ecoturismo Risaralda

El proyecto Ecoturismo Risaralda está dividido en dos componentes principales:

- **Backend:** desarrollado en Laravel (carpeta `backend`)
- **Frontend:** desarrollado en React (carpeta `front/react`)

Ambos componentes funcionan de manera independiente y deben ejecutarse simultáneamente en dos terminales diferentes para que el sistema opere correctamente.

---

## 1. Requisitos Previos

Antes de instalar y ejecutar el proyecto, es necesario tener instalado en el equipo:

- PHP
- Composer
- Node.js
- npm
- MySQL o el gestor de base de datos configurado en el proyecto

---

## 2. Instalación del Proyecto

Este proceso se realiza una sola vez, cuando se clona el proyecto por primera vez o cuando se eliminan las dependencias.

---

### 2.1 Instalación del Backend (Laravel)

1. Abrir una terminal en la raíz del proyecto.
2. Ingresar a la carpeta del backend:
```bash
cd backend
```
3. Instalar las dependencias de Laravel:
```bash
composer install
```
4. Configurar el archivo de entorno:
```bash
cp .env.example .env
```
5. Generar la clave de la aplicación:
```bash
php artisan key:generate
```
6. Configurar las variables de entorno en el archivo `.env`, especialmente las relacionadas con la base de datos.
7. Ejecutar las migraciones:
```bash
php artisan migrate
```

Con esto el backend queda correctamente instalado.

---

### 2.2 Instalación del Frontend (React)

En una nueva terminal (o después de finalizar el backend):

1. Ingresar a la carpeta del frontend:
```bash
cd frontend
cd React
```
2. Instalar las dependencias del proyecto:
```bash
npm install
```

Este comando descarga todas las librerías necesarias definidas en el archivo `package.json`.

> **Para tener en cuenta**
> El comando `npm install` (o `npm i`) se ejecuta únicamente:
> - La primera vez que se clona el proyecto.
> - Cuando se eliminan las carpetas `node_modules`.
> - Cuando se agregan nuevas dependencias al proyecto.
>
> No es necesario ejecutarlo cada vez que se inicia el sistema.

---

## 3. Ejecución del Proyecto

Para que el sistema funcione correctamente, se deben iniciar dos servidores en dos terminales diferentes.

---

### 3.1 Ejecutar el Backend

En la primera terminal:
```bash
cd backend
php artisan serve
```

Esto iniciará el servidor de Laravel, normalmente en:
```
http://127.0.0.1:8000
```

---

### 3.2 Ejecutar el Frontend

En la segunda terminal:
```bash
cd frontend
cd React
npm run dev
```

Este comando iniciará el servidor de desarrollo de React, generalmente en:
```
http://localhost:5173
```

---

## 4. Flujo de Ejecución Correcto

El orden correcto para levantar el sistema es:

1. Ejecutar el servidor del backend.
2. Ejecutar el servidor del frontend.
3. Acceder a la URL del frontend desde el navegador.

El frontend consumirá automáticamente los servicios del backend siempre que ambos servidores estén activos.

---

## 5. Consideraciones Importantes

- Ambos servidores deben estar ejecutándose al mismo tiempo.
- Si uno de los dos se detiene, el sistema no funcionará correctamente.
- Si ocurre un error relacionado con dependencias, verificar que se haya ejecutado correctamente:
  - `composer install` en el backend.
  - `npm install` en el frontend.