A medida que avanzamos en nuestro proyecto, es esencial mantener un código limpio y organizado para garantizar la eficiencia y la escalabilidad a largo plazo. Sin embargo, en nuestro continuo esfuerzo por lograr este objetivo, es crucial ser conscientes de ciertos indicadores que podrían señalar áreas de mejora en nuestro código. Estos indicadores, conocidos como "bad smells" o "malos olores", pueden no ser errores, pero pueden indicar patrones o prácticas que podrían resultar problemáticas en el futuro si no se abordan adecuadamente.

Nos gustaría destacar tres "bad smells" específicos que hemos notado en nuestro código y que creemos que vale la pena discutir y abordar como equipo. A continuación mostramos la seccion de codigo sobre la cual enfocaremos nuestro abordaje:

# Antes:

![image](https://github.com/MISW-4201-ProcesosDesarrolloAgil/MISW4201-202411-Frontend-Grupo18/assets/142058726/3bbabc01-8e37-4f0d-b797-d0e329ba359b)

![image](https://github.com/MISW-4201-ProcesosDesarrolloAgil/MISW4201-202411-Frontend-Grupo18/assets/142058726/1501b1e8-b092-4c69-a589-4aa974d6a40d)

![image](https://github.com/MISW-4201-ProcesosDesarrolloAgil/MISW4201-202411-Frontend-Grupo18/assets/142058726/5efb4123-022a-4f64-8251-c80417bcdc23)


# 1. Duplicación de código:

### Explicación: 

La duplicación de código es un problema común que ocurre cuando hay fragmentos de código similares o idénticos repetidos en diferentes partes de la aplicación. En el código original, observamos que las secciones de ingresos y egresos compartían una estructura similar para listar los movimientos. Esto incluía la verificación del rol del usuario, la comprobación de si hay elementos en la lista y la iteración sobre los movimientos para mostrarlos en una tabla.

### Corrección: 

Para abordar este "bad smell", se creó un nuevo componente llamado app-lista-movimientos que encapsula la lógica común para listar los movimientos. Este componente toma como entrada el título (Ingresos o Egresos), la lista de movimientos y el rol del usuario. Ahora, la lógica para mostrar los movimientos se centraliza en un único lugar, eliminando la duplicación de código y promoviendo la reutilización.

# 2. Lógica de presentación en el código:

### Explicación: 

La lógica de presentación se refiere a la toma de decisiones sobre qué elementos mostrar u ocultar en función del estado de la aplicación o las propiedades del usuario. En el código original, esta lógica estaba directamente mezclada con el HTML, específicamente dentro de los bloques *ngIf en el código HTML. Esto dificultaba la comprensión y mantenimiento del código, ya que cualquier cambio en la lógica de presentación requeriría modificaciones en el código HTML.


### Corrección: 

Para solucionar este problema, la lógica de presentación se movió al componente TypeScript asociado (app-lista-movimientos.component.ts). En este componente, se verificó el rol del usuario y se decidió qué elementos mostrar u ocultar. El HTML ahora se vincula a las propiedades del componente para reflejar estas decisiones de presentación, lo que hace que el código sea más claro y mantenible.

# 3. Exceso de responsabilidad en el componente:

### Explicación: 

El exceso de responsabilidad ocurre cuando un componente asume demasiadas tareas diferentes, lo que dificulta su comprensión y mantenimiento. En el código original, el componente era responsable tanto de la presentación de la lista de movimientos como de la lógica de negocio, como la creación, edición y eliminación de movimientos, además de la manipulación del estado del rol del usuario.

### Corrección: 

Para abordar este problema, se dividió el componente en dos partes más especializadas: app-lista-movimientos y app-movimiento-concepto. El primero se encarga de mostrar la lista de movimientos y las acciones asociadas, mientras que el segundo se encarga de mostrar los detalles de un movimiento. Esta división de responsabilidades mejora la modularidad del código y facilita su comprensión y mantenimiento.

# Despues: 

![image](https://github.com/MISW-4201-ProcesosDesarrolloAgil/MISW4201-202411-Frontend-Grupo18/assets/142058726/23459e9a-9f44-4169-9bdf-5e2a59d45a45)

![image](https://github.com/MISW-4201-ProcesosDesarrolloAgil/MISW4201-202411-Frontend-Grupo18/assets/142058726/160dddce-bbfa-41e3-8221-1e86a6b36ad2)
