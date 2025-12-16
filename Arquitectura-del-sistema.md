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




