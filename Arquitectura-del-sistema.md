# Arquitectura del sistema

## Estilo arquitectónico

La plataforma EcoTurismoRisaralda utiliza una arquitectura basada en aplicaciones web, separando las responsabilidades entre el frontend, el backend y la base de datos. Este enfoque permite una mejor organización del sistema y facilita su mantenimiento y escalabilidad.

## Componentes principales

El sistema está compuesto por los siguientes componentes:

### Frontend
- Interfaz web desarrollada bajo el enfoque React.
- Permite a los usuarios interactuar con la plataforma.
- Consume los servicios expuestos por el backend.

### Backend
- Encargado de la lógica del negocio.
- Gestiona la autenticación de usuarios y roles.
- Procesa las solicitudes del frontend.
- Se comunica con la base de datos.

### Base de datos
- Almacena la información del sistema.
- Guarda datos de usuarios, lugares ecoturísticos, hospedajes y actividades.

## Flujo general del sistema

1. El usuario accede a la plataforma desde el navegador.
2. El frontend envía las solicitudes al backend.
3. El backend procesa la información y consulta la base de datos.
4. La base de datos retorna los datos al backend.
5. El backend responde al frontend.
6. El frontend muestra la información al usuario.

## Tecnologías utilizadas

- Frontend: Aplicación web con enfoque React.
- Backend: Servicio backend para la gestión del sistema.
- Base de datos: Sistema de gestión de base de datos relacional.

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

<img width="835" height="772" alt="Diagrama de Clases" src="https://github.com/user-attachments/assets/4575ae26-67db-4c21-bc8c-d49ba576db93" />

### Diagrama de despliegue

El diagrama de despliegue muestra la distribución física de la plataforma EcoTurismoRisaralda, indicando cómo los usuarios acceden al sistema a través de un navegador web, la ejecución del frontend y backend en un servidor de aplicaciones y la conexión con el servidor de base de datos.

<img width="842" height="281" alt="Diagrama de Despliegue" src="https://github.com/user-attachments/assets/928d2593-d109-4fa6-bb7b-9fed926590d2" />

### Diagrama de secuencia

El diagrama de secuencia representa el flujo de interacción entre el usuario, el frontend, el backend y la base de datos durante la consulta de información en la plataforma EcoTurismoRisaralda.

<img width="837" height="425" alt="Diagrama de Secuencia" src="https://github.com/user-attachments/assets/0366d705-a6c3-4670-a6f4-0cb7a34b04d5" />

