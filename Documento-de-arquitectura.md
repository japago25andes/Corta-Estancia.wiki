# Objetivo

* **Mejorar la Interfaz Gráfica de la Aplicación:** El objetivo principal aquí es modernizar la interfaz de usuario de la aplicación, migrando de un estilo de "Multiple Pages" a un estilo de "Single Page" para hacer que la aplicación sea más atractiva y mejorar la navegación para los usuarios. Esto debería hacer que la aplicación sea más fácil de usar y más atractiva visualmente.
* **Agregar la Planificación del Mantenimiento de las Propiedades:** El objetivo es permitir que los administradores gestionen actividades de mantenimiento para las propiedades que administran. Esto incluye la capacidad de programar actividades de mantenimiento periódicas, hacer un seguimiento de su ejecución y recibir notificaciones para garantizar que se realicen a tiempo.
* **Agregar un Módulo para Consulta de Propietarios:** Se busca proporcionar a los propietarios de las propiedades la capacidad de acceder a la plataforma y consultar información sobre sus propiedades. Esto incluye detalles de propiedad, reservas y registros de ingresos y gastos. El objetivo es brindar transparencia y acceso a la información relevante de manera conveniente.
* **Mejorar el Módulo de Ingresos y Gastos:** El objetivo es mejorar la gestión de ingresos y gastos al permitir la clasificación en diferentes categorías. Esto facilitará el análisis del rendimiento de las propiedades por categoría y proporcionará un indicador de eficiencia para cada propiedad. También se busca mejorar los informes, incluyendo un resumen por categoría y la capacidad de que los propietarios vean un resumen de todas sus propiedades.

# Descripción

El Documento de Arquitectura del Proyecto "Corta Estancia" es un componente crucial en el desarrollo de la aplicación dedicada a la administración de rentas de corta estancia. Esta documentación proporciona una guía detallada sobre la estructura, componentes y funcionalidades del sistema, así como su integración con los nuevos requisitos y objetivos del proyecto.

El objetivo principal de este documento es definir la arquitectura técnica necesaria para llevar a cabo las mejoras y adiciones planificadas en la aplicación "Corta Estancia". Se enfocará en la implementación de nuevas funcionalidades, como la planificación del mantenimiento de propiedades, la mejora de la interfaz de usuario, la integración de un módulo para la consulta de propietarios y la optimización del módulo de ingresos y gastos.
Para lograr estos objetivos, el documento de arquitectura proporcionará una descripción detallada de la arquitectura propuesta, incluyendo los componentes del sistema, la infraestructura tecnológica necesaria, los patrones de diseño a utilizar y los principios de desarrollo que guiarán la implementación.

Además, este documento servirá como una herramienta de comunicación y referencia para todos los miembros del equipo de desarrollo, asegurando una comprensión común de la arquitectura del sistema y facilitando la colaboración efectiva durante el proceso de desarrollo.

# Estructura del Documento

## 1. Información del equipo de desarrollo


|**Proyecto**|Corta Estancia| |
|-|-|-|
|**Grupo**|Grupo 18| |
| **Integrantes** | **Nombre** | **Rol** |
||Angel Racini Meza|Scrum Master |
||Miguel Fair Guatava Castiblanco|Desarrollador |
||John Alexander Pardo Gonzalez|Desarrollador/Product Owner Proxi |
||Francisco Robles Laymuns|Desarrollador / DevOps |

## 2. Contexto del problema

El negocio del proyecto "Corta Estancia" se enmarca en el sector de la administración de rentas de corta estancia, que ha experimentado un notable crecimiento en los últimos años gracias al auge de plataformas como Airbnb o Booking. Este sector involucra la gestión integral de propiedades destinadas al alquiler temporal, donde los propietarios delegan en un administrador todas las tareas relacionadas con la gestión y logística requerida para brindar un servicio eficiente a los huéspedes.

La problemática principal radica en la necesidad de optimizar y mejorar la gestión de estas propiedades para garantizar una experiencia satisfactoria tanto para los propietarios como para los huéspedes. Actualmente, la aplicación "Corta Estancia" cuenta con funcionalidades básicas para la gestión de propiedades, reservas e ingresos y gastos, pero carece de características clave que podrían mejorar significativamente su utilidad y atractivo para los usuarios.

La solución esperada consiste en evolucionar la aplicación "Corta Estancia" para convertirla en un Producto Mínimo Viable (MVP) completamente funcional y atractivo. Esto implica la incorporación de nuevas funcionalidades, como la planificación del mantenimiento de propiedades, la mejora de la interfaz gráfica, la implementación de un módulo para la consulta de propietarios y la optimización del módulo de ingresos y gastos. Estas mejoras no solo mejorarán la experiencia del usuario, sino que también aumentarán la eficiencia operativa y la transparencia en la gestión de las propiedades de alquiler de corta estancia.

## 3. Requerimientos

Seguir el siguiente link:

[Historias de usuario](https://cortaestanciabusters.atlassian.net/jira/software/c/projects/CIB001/boards/2/backlog)

## 4. Estrategia de arquitectura

* **Vista de contexto**

![image](https://github.com/MISW-4201-ProcesosDesarrolloAgil/MISW4201-202411-Frontend-Grupo18/assets/142058726/2ecadf96-b52b-4ab8-a9cf-fe6ed2bc2292)

* **Vista funcional**

![image](https://github.com/MISW-4201-ProcesosDesarrolloAgil/MISW4201-202411-Frontend-Grupo18/assets/142058726/c8fe36c8-9c5c-4ada-b0d8-8485efc546d1)

* **Vista de informacion**

![Imagen de WhatsApp 2024-02-10 a las 07 13 36_e7d8d516](https://github.com/MISW-4201-ProcesosDesarrolloAgil/MISW4201-202411-Frontend-Grupo18/assets/142058726/a29c2701-fb07-41d0-8b74-44aa612745df)

* **Flujo de navegacion**

![Sin título](https://github.com/MISW-4201-ProcesosDesarrolloAgil/MISW4201-202411-Frontend-Grupo18/assets/142058726/8e527d50-4210-4ded-ada5-fe67a230f3e5)

* **Vista de despliegue**

![image](https://github.com/MISW-4201-ProcesosDesarrolloAgil/MISW4201-202411-Frontend-Grupo18/assets/142058726/bfe42743-9e54-4ce4-be59-d0406221a771)

