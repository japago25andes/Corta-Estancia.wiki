
## GitFlow

El flujo de trabajo GitFlow implementado en el proyecto "Corta Estancia" sigue una estructura clara y organizada. Las ramas principales incluyen Main (o Master), Release y Develop. Se utilizan ramas de características (features) para desarrollar funcionalidades específicas, las cuales se fusionan de vuelta en Develop una vez completadas. Las ramas de Release se crean para preparar versiones estables del software antes de su entrega. Este flujo de trabajo facilita una gestión eficiente del desarrollo y una colaboración fluida entre los miembros del equipo.

### Repositorios
---

| Nombre              | Ubicación                                              | Propósito                                   |
|---------------------|--------------------------------------------------------|---------------------------------------------|
| Backend             | [https://github.com/MISW-4201-ProcesosDesarrolloAgil/MISW4201-202411-Backend-Grupo18](https://github.com/MISW-4201-ProcesosDesarrolloAgil/MISW4201-202411-Backend-Grupo18)   | Repositorio para el desarrollo del backend. |
| Frontend            | [https://github.com/MISW-4201-ProcesosDesarrolloAgil/MISW4201-202411-Frontend-Grupo18](https://github.com/MISW-4201-ProcesosDesarrolloAgil/MISW4201-202411-Frontend-Grupo18) | Repositorio para el desarrollo del frontend.|


  
### Ramas
---
  
|Nombre rama   |Proposito   |
|---|---|
|Master / Main   | Esta rama contiene el paquete de funcionalidades entregadas al cliente.   |
|Release   | Esta rama contiene el paquete de funcionalidades listas para ser entregadas al cliente, aqui­ se pueden realizar ajustes menores a la funcionalidad, pruebas o documentacion de codigo.   |
|Develop | En esta rama se integran los cambios desarrollados en cada feature. |
|Features   | Cada rama feature contiene la implementacion de una funcionalidad o historia de usuario. |

### Flujo
---

![GitFlow](https://github.com/MISW-4201-ProcesosDesarrolloAgil/MISW4201-202411-Frontend-Grupo18/blob/main/imagenes/GitFlow.jpg)
  
### Acuerdos
---
### Creación y Clonación de Repositorios

| Acción                | Quién                 | Cuándo                       | Dónde                                    |
|-----------------------|-----------------------|------------------------------|------------------------------------------|
| Creación Repositorio  | Líder de equipo       | Al inicio del proyecto       | GitHub (en la creación del repositorio) |
| Clonación Repositorio | Todos los miembros    | Antes de comenzar a trabajar | Localmente (con Git)                    |

### Actualizaciones y Mezclas (Integraciones)

| Acción                 | Quién                   | Cuándo                                                   | Dónde                                                 |
|------------------------|-------------------------|----------------------------------------------------------|-------------------------------------------------------|
| Actualizaciones        | Responsable del cambio  | Después de completar una tarea o funcionalidad           | Ramas locales y repositorio remoto                    |
| Mezclas (Integraciones)| Responsable del cambio  | Antes de fusionar una rama con otra (e.g., Feature a Develop, Develop a Release) | Ramas locales y repositorio remoto              |

### Convención de Nombres de Ramas

- **Main**: Rama principal, solo para versiones estables y entregadas al cliente.
- **Release**: Rama que contiene el paquete de funcionalidades listas para ser entregadas.
- **Develop**: Rama donde se integran los cambios desarrollados en cada feature antes de ser enviados a la rama de Release o Main.
- **Feature/{nombre}**: Ramas feature que contienen la implementación de una funcionalidad o historia de usuario específica. El nombre debe ser descriptivo y claro sobre la funcionalidad que se está desarrollando.

### Política de Ramas

- **Main**: Protegida, solo se puede modificar mediante pull requests desde Release.
- **Release**: Protegida, solo se puede modificar mediante pull requests desde Develop o hotfixes.
- **Develop**: Protegida, solo se puede modificar mediante pull requests desde Features.
- **Feature/{nombre}**: Ramas locales para desarrollo de funcionalidades. Se fusionan con Develop una vez completadas.

### Comentarios en Pull Requests

Todos los pull requests deben incluir comentarios claros y detallados sobre los cambios realizados, así como referencias a las historias de usuario o problemas asociados.

### Revisión de Código

Todos los cambios deben pasar por una revisión de código antes de ser fusionados. Los miembros del equipo deben revisar el código de los demás y proporcionar comentarios constructivos para mejorar la calidad del código.

### Política de Ramas Protegidas

Las ramas Main, Release y Develop deben estar protegidas para evitar modificaciones directas. Los cambios en estas ramas deben realizarse mediante pull requests y pasar por una revisión de código antes de ser fusionados.

### Gestión de Versiones

Se seguirá un sistema semántico de versiones para etiquetar las versiones del software. Cada versión deberá ir acompañada de notas de lanzamiento detalladas que describan los cambios realizados.

### Comunicación y Coordinación

Se fomentará una comunicación abierta y constante entre los miembros del equipo a través de reuniones regulares, canales de comunicación como Slack y comentarios en pull requests.

### Resolución de Conflictos

Cualquier conflicto surgido durante el desarrollo será abordado de manera colaborativa y respetuosa, buscando siempre el consenso y la mejor solución para el proyecto.

