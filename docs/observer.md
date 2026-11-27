# Documentación del patrón Observer — Rubik Simulator 3D

> Este documento desarrolla únicamente la solución Observer de esta aplicación. Las soluciones Singleton y Factory Method se documentan en sus proyectos correspondientes.

## Sección I · Planteamiento y justificación del problema

### Escenario

Un simulador web de Rubik debe mantener sincronizados varios elementos cuando cambia el cubo: el contador de movimientos, el cronómetro, el estado de la partida, el historial, la escena 3D y, en la demostración de consola, un registro de eventos. El cambio puede ser un giro, una mezcla o un reinicio.

### Problema sin Observer

Una solución directa podría hacer que `RubikCube` conociera y llamara explícitamente a cada componente o servicio: actualizar el contador, detener o arrancar el cronómetro, refrescar React y cambiar el historial. Esto produciría acoplamiento entre las reglas del cubo y detalles de presentación. Agregar otro consumidor obligaría a modificar el modelo; también sería fácil olvidar actualizar uno de los elementos ante algún tipo de operación. Si el modelo importara React, además dejaría de poder reutilizarse cómodamente desde una demo de consola o desde pruebas aisladas.

### Justificación

Observer encaja porque hay un objeto cuyo estado cambia —`RubikCube`, el *Subject*— y varios objetos independientes que necesitan reaccionar. El sujeto publica eventos tipados sin decidir cómo se procesan. Cada observador implementa `Observer<CubeEvent>` y responde según su responsabilidad. Así, la lógica del cubo puede operar sin depender de React, del cronómetro ni de los paneles.

## Sección II · Diseño arquitectónico

### Roles del patrón en la aplicación

- **Subject:** `RubikCube`, mantiene un conjunto de observadores y ofrece suscripción, baja y notificación.
- **Observer:** `Observer<T>` define el contrato `update(event)`.
- **Concrete Observers:** `MoveCounterObserver`, `TimerObserver`, `GameStatusObserver`, `MoveHistoryObserver`, `RefreshObserver` y `ConsoleLogObserver`.
- **Evento:** `CubeEvent`, unión discriminada con los tipos `move`, `scramble` y `reset`.
- **Cliente/configuración:** `useRubikCube` conecta los observadores de interfaz durante el ciclo de vida de React. `demo.ts` muestra una configuración de consola.

### Diagrama UML de clases

El diagrama editable está en [`docs/observer-uml.drawio`](observer-uml.drawio). Abrilo en [diagrams.net](https://app.diagrams.net/) con **File → Open From → Device**, o importalo arrastrando el archivo al lienzo. Desde ahí podés exportarlo como PNG, SVG o PDF para pegarlo en el documento de entrega.

`+` indica visibilidad pública y `-` privada. TypeScript no utiliza `#` en estas clases para miembros protegidos; no hay atributos o métodos protegidos relevantes en esta solución. Los nombres internos de atributos privados del diagrama son descriptivos: en el código, algunos están declarados como campos privados con nombres equivalentes.

### Flujo de eventos

`applyMove` modifica las piezas y luego notifica `{ type: "move", move, isSolved }`. `scramble` aplica una secuencia y publica un único evento con todos los movimientos. `reset` restaura las piezas y publica `reset`. Los observadores interpretan esos eventos de manera independiente. `RefreshObserver` se suscribe al final en el hook para solicitar un render después de que los observadores de datos ya actualizaron su estado.

## Sección III · Implementación práctica

### Código y ejecución

La implementación completa está en el repositorio personal:

- [Repositorio GitHub — Rubiks Simulator 3D](https://github.com/NickSPC/Proyecto-de-Dise-o-de-Software-Rubiks-Simulator-)
- Núcleo del patrón: `src/patterns/Observer.ts`, `src/patterns/Subject.ts`, `src/models/CubeEvent.ts` y `src/models/RubikCube.ts`.
- Observadores concretos: `src/observers/`.
- Clientes de demostración: `src/demo.ts` (consola) y `src/hooks/useRubikCube.ts` (interfaz web).

El proyecto usa TypeScript `~6.0.3` (versión fijada por `package.json`) y Node.js con npm. Para ejecutar la demostración autoejecutable desde la raíz:

```bash
npm install
npm run demo
```

La demo suscribe los observadores, ejecuta movimientos, comprueba el estado resuelto, mezcla el cubo, retira el logger, reinicia y verifica una secuencia final. Para iniciar la aplicación web se usa `npm run dev`.

### Correspondencia con el código

`RubikCube` implementa `Subject<CubeEvent>` y almacena sus suscriptores en un `Set`, que evita registrar dos veces la misma instancia. `Observer<T>` declara `update(event: T): void`. Los observadores mantienen estado propio y responden a cada evento: por ejemplo, el contador se reinicia al mezclar o reiniciar; el cronómetro mide los tramos durante los que la partida está sin resolver; el historial conserva la mezcla y los movimientos posteriores. El hook elimina las suscripciones al desmontar, evitando dejar referencias activas a los observadores de esa instancia de React.

## Sección IV · Análisis crítico y principios SOLID

### Relación con SOLID

- **SRP (Responsabilidad Única):** cada observador tiene una tarea acotada: contar, medir tiempo, describir el estado, conservar historial, refrescar la interfaz o registrar eventos. `RubikCube` conserva la responsabilidad de mantener y modificar el estado del cubo; además gestiona el mecanismo de notificación propio del patrón.
- **OCP (Abierto/Cerrado):** se puede incorporar un observador nuevo implementando `Observer<CubeEvent>` y suscribiéndolo, sin reescribir las reglas de los giros. La lista de suscripciones del hook o del cliente sí debe configurarse para conectar ese nuevo consumidor.
- **DIP (Inversión de Dependencias):** `RubikCube` trata a los consumidores mediante la abstracción `Observer<CubeEvent>`, no mediante clases concretas de UI. Los consumidores también reaccionan al contrato común y al tipo de evento.
- **ISP (Segregación de Interfaces):** el contrato `Observer` es pequeño y solo exige `update`. `Subject` concentra las operaciones de suscripción y notificación. Los observadores no implementan operaciones que no necesitan.
- **LSP (Sustitución de Liskov):** cualquiera de los observadores concretos puede registrarse donde se espera `Observer<CubeEvent>`, siempre que cumpla su contrato y procese correctamente los eventos.

Una tensión es que los consumidores de `CubeEvent` deben conocer sus variantes y reaccionar ante ellas. Si el evento cambia, los observadores pueden necesitar ajustes. Además, `RubikCube` conoce el protocolo genérico de Observer y mantiene la colección de suscriptores; el patrón elimina dependencias de los observadores concretos, pero no todo acoplamiento.

### Ventajas y desventajas técnicas

**Ventajas.** El modelo se mantiene desacoplado de React y de las responsabilidades de presentación. Agregar una reacción, como analítica o persistencia, puede hacerse con otro observador. Cada clase se puede probar por separado alimentándola con eventos, y la misma lógica del cubo se reutiliza tanto en la interfaz como en `demo.ts`. La baja explícita de suscriptores ayuda a evitar referencias activas innecesarias.

**Desventajas y límites.** La comunicación indirecta puede dificultar seguir el flujo si hay muchos observadores. El orden de notificación importa en la integración con React; por eso el hook suscribe `RefreshObserver` al final. La notificación es síncrona: un observador lento retrasa la operación que emitió el evento. Si un observador lanza una excepción, el bucle actual de `notify` puede impedir que los siguientes reciban ese evento. Las referencias retenidas por suscriptores que no se desuscriben pueden causar fugas de memoria; el hook limpia sus propias suscripciones, mientras que cualquier otro cliente debe hacer lo mismo. En esta app, que corre en el hilo principal de JavaScript, no se implementa sincronización multihilo; en un entorno concurrente habría que proteger el estado compartido. Para un modelo pequeño, mantener eventos, interfaces y observadores añade más estructura que una llamada directa, así que el beneficio proviene de los múltiples consumidores presentes en esta aplicación.
