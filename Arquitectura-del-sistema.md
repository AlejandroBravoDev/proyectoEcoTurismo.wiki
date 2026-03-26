## Arquitectura del sistema

### Estilo arquitectónico

La plataforma EcoTurismoRisaralda utiliza una **arquitectura cliente-servidor desacoplada**, separando el frontend del backend en repositorios y proyectos independientes. Esta separación permite escalar, mantener y desplegar cada componente de forma autónoma.

La comunicación entre el frontend y el backend se realiza a través de una **API REST**, intercambiando datos en formato **JSON** mediante el protocolo **HTTP/HTTPS**.

---

### Componentes principales

#### Frontend

- Aplicación web desarrollada con **React**.
- Permite a los usuarios interactuar con la plataforma de forma visual e intuitiva.
- Consume los servicios expuestos por la API REST del backend.
- Desplegado de forma independiente.

#### Backend

- Desarrollado con el framework **Laravel (PHP)**.
- Gestiona la lógica de negocio, autenticación y roles.
- Expone endpoints REST consumidos por el frontend.
- Se comunica con la base de datos relacional.

#### Base de datos

- Sistema de gestión de base de datos **MySQL**.
- Almacena usuarios, lugares ecoturísticos, hospedajes, reseñas y favoritos.

---

### Flujo general del sistema

```
Usuario (Navegador)
       │
       ▼
  [Frontend React]
       │  HTTP/HTTPS (JSON)
       ▼
  [Backend Laravel — API REST]
       │  Consultas SQL
       ▼
  [Base de datos MySQL]
```

1. El usuario accede a la plataforma desde su navegador.
2. El frontend realiza solicitudes HTTP a la API del backend.
3. El backend procesa la solicitud, aplica la lógica de negocio y consulta la base de datos.
4. La base de datos retorna los datos solicitados.
5. El backend responde al frontend con datos en formato JSON.
6. El frontend renderiza la información al usuario.

---

### Tecnologías utilizadas

| Capa | Tecnología |
|------|-----------|
| Frontend | React (JavaScript) |
| Backend | Laravel (PHP) |
| Base de datos | MySQL |
| Comunicación | API REST — HTTP/HTTPS — JSON |

---

## Diagramas del sistema

En esta sección se presentan los diagramas que describen la estructura y funcionamiento general de la plataforma EcoTurismoRisaralda.

### Diagrama de casos de uso

El diagrama de casos de uso describe las funcionalidades principales de la plataforma EcoTurismoRisaralda y la interacción entre los actores del sistema, que corresponden al turista/usuario y al administrador.

<img width="953" height="667" alt="diagrama casos de uso" src="https://github.com/user-attachments/assets/baa85a1f-c660-45a7-9fcd-a2120dc467bf" />

### Diagrama de arquitectura del sistema

El diagrama de arquitectura del sistema muestra la estructura general de la plataforma EcoTurismoRisaralda, evidenciando la comunicación entre el frontend desarrollado en React, el backend basado en una API REST y la base de datos relacional.

<img width="512" height="603" alt="Diagrama de Arquitectura del Sistema" src="https://github.com/user-attachments/assets/391fa364-36f8-4f5a-b491-0a4f3a0ff942" />

### Diagrama de clases

El diagrama de clases representa la estructura lógica del sistema EcoTurismoRisaralda, mostrando las clases principales, sus atributos, métodos básicos y las relaciones existentes entre ellas.

![WhatsApp Image 2026-02-17 at 10 41 41 AM](https://github.com/user-attachments/assets/e7197503-9d2f-4e72-b070-8ca2c282ab9d)

### Diagrama de despliegue

El diagrama de despliegue muestra la distribución física de la plataforma EcoTurismoRisaralda, indicando cómo los usuarios acceden al sistema a través de un navegador web, la ejecución del frontend y backend en un servidor de aplicaciones y la conexión con el servidor de base de datos.

<img width="842" height="281" alt="Diagrama de Despliegue" src="https://github.com/user-attachments/assets/928d2593-d109-4fa6-bb7b-9fed926590d2" />

### Diagrama de secuencia

El diagrama de secuencia representa el flujo de interacción entre el usuario, el frontend, el backend y la base de datos durante la consulta de información en la plataforma EcoTurismoRisaralda.

<img width="837" height="425" alt="Diagrama de Secuencia" src="https://github.com/user-attachments/assets/0366d705-a6c3-4670-a6f4-0cb7a34b04d5" />

