# Documentación del patrón Observer — Rubik Simulator 3D

> Este documento desarrolla únicamente la solución Observer de esta aplicación. Las soluciones Singleton y Factory Method se documentan en sus proyectos correspondientes.

## Qué debe mostrar el programa y dónde se cumple

| Aspecto                                  | Qué se pide para Observer                                                                                                                                | Dónde se cumple                                                                                                                                       |
| ---------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| Problema que resuelve                    | Varios componentes que deben enterarse automáticamente cuando cambia el estado de otro.                                                                  | Sección I: el cubo cambia y el contador, el cronómetro, el estado, el historial y la pantalla deben reaccionar.                                       |
| Diagrama UML (Sección II)                | Interfaz del sujeto (suscribir, desuscribir, notificar), interfaz del observador (actualizar), un sujeto concreto y al menos dos observadores concretos. | `Subject<T>`, `Observer<T>`, el sujeto concreto `RubikCube` y seis observadores concretos.                                                            |
| Código (Sección III)                     | El sujeto notifica a todos los observadores registrados cada vez que cambia su estado, sin conocer sus clases concretas.                                 | `RubikCube.notify` recorre los suscriptores y llama a `update`. `applyMove`, `scramble` y `reset` notifican. `RubikCube` solo importa las interfaces. |
| Clase de prueba (Sección III)            | Demostrar que un cambio de estado del sujeto notifica automáticamente a varios observadores.                                                             | `src/demo.ts` (Client por consola) y las pruebas automáticas de `src/models/RubikCube.test.ts`.                                                       |
| Punto de partida para SOLID (Sección IV) | Beneficio para el principio Abierto/Cerrado.                                                                                                             | `MoveHistoryObserver` se sumó después de los demás observadores sin modificar `RubikCube`.                                                            |
| Desventajas a considerar (Sección IV)    | Fugas de memoria por referencias activas.                                                                                                                | `RubikCube` retiene a sus suscriptores en el `Set` `observers`; se evita con `unsubscribe` y con la limpieza del `useEffect` en `useRubikCube`.       |

## Sección I · Planteamiento y justificación del problema

### Escenario

Una academia de cubo Rubik ofrece una aplicación web para que sus alumnos practiquen la resolución del cubo 3×3. Cada vez que el alumno cambia el cubo, varios elementos deben enterarse y reaccionar al mismo tiempo: el contador de movimientos, el cronómetro, el estado de la partida, el historial, la escena 3D y, en la demostración de consola, un registro de eventos. El cambio puede ser un giro, una mezcla o un reinicio.

El producto además crece: la academia quiere sumar rankings, logros, sonidos y estadísticas por alumno, y cada función nueva también necesita enterarse de lo que pasa en el cubo. Es el problema que resuelve Observer: varios componentes que deben enterarse automáticamente cuando cambia el estado de otro.

### Problema sin Observer

Una solución directa podría hacer que `RubikCube` conociera y llamara explícitamente a cada componente o servicio: actualizar el contador, detener o arrancar el cronómetro, refrescar React y cambiar el historial.

```ts
// Solución convencional: el cubo conoce y llama a cada módulo
class RubikCube {
  private view: CubeView;
  private counter: MoveCounter;
  private timer: Timer;
  private status: GameStatus;
  private history: MoveHistory;

  applyMove(move: Move): void {
    this.rotateLayer(move);
    this.view.redraw(this);
    this.counter.increment();
    this.timer.onMove(this.isSolved());
    this.status.update(this.isSolved());
    this.history.add(move);
  }
}
```

Este diseño produce varios problemas:

- **Acoplamiento fuerte:** las reglas del cubo quedan atadas a detalles de presentación. Si el modelo importara React, dejaría de poder reutilizarse cómodamente desde una demo de consola o desde pruebas aisladas.
- **Rigidez ante el cambio:** agregar otro consumidor, como un ranking o un sonido, obligaría a modificar el modelo. También sería fácil olvidar actualizar uno de los elementos ante algún tipo de operación (giro, mezcla o reinicio).
- **Duplicación y desperdicio de recursos:** `isSolved()` recorre las 26 piezas y cada módulo lo repetiría. La alternativa, que cada módulo consulte cada tanto si el cubo cambió (_polling_), gasta procesamiento y puede notar los cambios tarde.
- **Responsabilidades mezcladas:** el cubo mezclaría las reglas del juego con la interfaz, el tiempo y las estadísticas.

### Justificación

Observer encaja porque hay un objeto cuyo estado cambia —`RubikCube`, el _Subject_— y varios objetos independientes que necesitan reaccionar. El sujeto publica eventos tipados sin decidir cómo se procesan. Cada observador implementa `Observer<CubeEvent>` y responde según su responsabilidad. Así, la lógica del cubo puede operar sin depender de React, del cronómetro ni de los paneles, y los observadores se suscriben o se dan de baja mientras la aplicación corre.

Los otros patrones de la lista no resuelven este problema: Singleton garantiza una única instancia, pero no dice cómo propagar cambios, y Factory Method delega la creación de objetos, pero tampoco resuelve la notificación.

## Sección II · Diseño arquitectónico

### Roles del patrón en la aplicación

- **Subject (interfaz de publicación):** `Subject<T>` define `subscribe`, `unsubscribe` y `notify`.
- **ConcreteSubject:** `RubikCube` implementa `Subject<CubeEvent>`. Mantiene un conjunto de observadores y notifica cuando cambia su estado.
- **Observer (interfaz de suscripción):** `Observer<T>` define el contrato `update(event)`.
- **ConcreteObservers:** `MoveCounterObserver`, `TimerObserver`, `GameStatusObserver`, `MoveHistoryObserver`, `RefreshObserver` y `ConsoleLogObserver`.
- **Evento:** `CubeEvent`, unión discriminada con los tipos `move`, `scramble` y `reset`.
- **Cliente/configuración:** `useRubikCube` conecta los observadores de interfaz durante el ciclo de vida de React. `demo.ts` muestra una configuración de consola.

### Diagrama UML de clases

![Diagrama de clases UML del patrón Observer en Rubik Simulator 3D](UML_RubikSimulator3D.png)

_Figura 1. Diagrama de clases del patrón Observer. Hay una versión vectorial en `UML_RubikSimulator3D.svg`._

Convenciones del diagrama:

- `RubikCube` implementa `Subject<CubeEvent>` (línea punteada con triángulo vacío) y conoce a los observadores solo a través de la interfaz `Observer` (agregación, de 0 a muchos).
- Los seis observadores concretos implementan `Observer<CubeEvent>`.
- `RubikCube` es dueño de sus 26 piezas `Cubie` (composición).
- `Client` crea el cubo y los observadores y los suscribe.

### Visibilidad de los miembros clave

`+` indica visibilidad pública y `-` privada. No aparece `#` (protegido) porque ningún miembro de las clases del patrón es protegido. Los miembros de una interfaz son siempre públicos.

| Clase o interfaz    | Miembro                                                                                         | Visibilidad |
| ------------------- | ----------------------------------------------------------------------------------------------- | ----------- |
| `Subject<T>`        | `subscribe`, `unsubscribe`, `notify`                                                            | `+`         |
| `Observer<T>`       | `update`                                                                                        | `+`         |
| `RubikCube`         | `observers: Set<Observer<CubeEvent>>`, `cubies`                                                 | `-`         |
| `RubikCube`         | `subscribe`, `unsubscribe`, `notify`, `applyMove`, `scramble`, `reset`, `isSolved`, `getCubies` | `+`         |
| `RubikCube`         | `rotateLayer`, `createCubies` (estático)                                                        | `-`         |
| Observers concretos | estado propio (por ejemplo `count`, `runningSince`, `moves`)                                    | `-`         |
| Observers concretos | `update` y los accesos de lectura (`moves`, `status`, `history`, `isRunning`, `elapsedMs`)      | `+`         |

### Flujo de eventos

`applyMove` modifica las piezas y luego notifica `{ type: "move", move, isSolved }`. `scramble` aplica una secuencia y publica un único evento con todos los movimientos. `reset` restaura las piezas y publica `reset`. Los observadores interpretan esos eventos de manera independiente. `RefreshObserver` se suscribe al final en el hook para solicitar un render después de que los observadores de datos ya actualizaron su estado.

## Sección III · Implementación práctica

### Código y ejecución

La implementación completa está en el repositorio personal:

- [Repositorio GitHub — Rubik Simulator 3D](https://github.com/NickSPC/Rubiks-Software-Design)
- Núcleo del patrón: `src/patterns/Observer.ts`, `src/patterns/Subject.ts`, `src/models/CubeEvent.ts` y `src/models/RubikCube.ts`.
- Observadores concretos: `src/observers/`.
- Clientes de demostración: `src/demo.ts` (consola) y `src/hooks/useRubikCube.ts` (interfaz web).

**Versiones.** El proyecto usa TypeScript 6.0.x (`~6.0.3` en `package.json`) y Node.js 24.21.0 con npm.

**Cómo se ejecuta.** Desde la raíz del repositorio:

```bash
npm install
npm run demo      # demostración del patrón por consola
npm test          # pruebas automáticas
npm run dev       # aplicación web
```

La demo suscribe los observadores, ejecuta movimientos, mezcla el cubo, retira el logger, reinicia y verifica una secuencia final. Después de cada paso imprime comprobaciones con ✓ o ✗ y, al terminar, un resumen.

### Restricciones del patrón en el código

- `RubikCube` implementa `Subject<CubeEvent>` y almacena sus suscriptores en un `Set` privado, que evita registrar dos veces la misma instancia.
- `RubikCube.notify` recorre el `Set` y llama a `update(event)` de cada observador. El archivo `RubikCube.ts` solo importa las interfaces `Subject` y `Observer`, no ninguna clase concreta: el sujeto no conoce a sus observadores.
- Los tres métodos que cambian el estado del cubo (`applyMove`, `scramble` y `reset`) notifican siempre.
- `Observer<T>` declara `update(event: T): void`.

### Prueba del comportamiento

`src/demo.ts` es el Client por consola. Suscribe cuatro observadores de datos y un logger, hace cuatro movimientos y muestra que todos reaccionan a la vez: el contador sube, el cronómetro corre, el estado pasa a "resuelto" cuando corresponde y el historial registra cada giro. Después mezcla el cubo (un único evento), retira el logger y comprueba que deja de recibir eventos mientras los demás siguen funcionando.

Además, las pruebas automáticas (`npm test`) comprueban, entre otras cosas, que el cubo avisa a todos los observadores suscritos, que uno desuscrito deja de recibir eventos, que suscribir dos veces el mismo observador no duplica los avisos y que se respeta el orden de suscripción.

### Correspondencia con el código

Los observadores mantienen estado propio y responden a cada evento: por ejemplo, el contador se reinicia al mezclar o reiniciar; el cronómetro mide los tramos durante los que la partida está sin resolver; el historial conserva la mezcla y los movimientos posteriores. El hook elimina las suscripciones al desmontar, evitando dejar referencias activas a los observadores de esa instancia de React.

## Sección IV · Análisis crítico y principios SOLID

### Relación con SOLID

- **OCP (Abierto/Cerrado), el principio más beneficiado:** se puede incorporar un observador nuevo implementando `Observer<CubeEvent>` y suscribiéndolo con `RubikCube.subscribe`, sin reescribir las reglas de los giros. En este proyecto, `MoveHistoryObserver` se agregó después de los demás observadores sin modificar `RubikCube.notify`. La lista de suscripciones del hook o del cliente sí debe configurarse para conectar ese nuevo consumidor.
- **SRP (Responsabilidad Única):** cada observador tiene una tarea acotada: contar (`MoveCounterObserver`), medir tiempo (`TimerObserver`), describir el estado (`GameStatusObserver`), conservar historial (`MoveHistoryObserver`), refrescar la interfaz (`RefreshObserver`) o registrar eventos (`ConsoleLogObserver`). `RubikCube` conserva la responsabilidad de mantener y modificar el estado del cubo; además gestiona el mecanismo de notificación propio del patrón.
- **DIP (Inversión de Dependencias):** `RubikCube` trata a los consumidores mediante la abstracción `Observer<CubeEvent>` y no mediante clases concretas de UI. Los consumidores también reaccionan al contrato común y al tipo de evento.
- **ISP (Segregación de Interfaces):** el contrato `Observer` es pequeño y solo exige `update`. `Subject` concentra las operaciones de suscripción y notificación. Los observadores no implementan operaciones que no necesitan.
- **LSP (Sustitución de Liskov):** cualquiera de los observadores concretos puede registrarse donde se espera `Observer<CubeEvent>`, siempre que cumpla su contrato y procese correctamente los eventos.

Una tensión es que los consumidores de `CubeEvent` deben conocer sus variantes y reaccionar ante ellas. Si el evento cambia, los observadores pueden necesitar ajustes. Además, `RubikCube` conoce el protocolo genérico de Observer y mantiene la colección de suscriptores; el patrón elimina dependencias de los observadores concretos, pero no todo acoplamiento.

### Ventajas y desventajas técnicas

**Ventajas.** El modelo se mantiene desacoplado de React y de las responsabilidades de presentación. Agregar una reacción, como analítica o persistencia, puede hacerse con otro observador. Cada clase se puede probar por separado alimentándola con eventos (en las pruebas se usa un observador espía que solo guarda los eventos recibidos), y la misma lógica del cubo se reutiliza tanto en la interfaz como en `demo.ts`.

**Desventajas y límites.**

- **Fugas de memoria por referencias activas.** `RubikCube` guarda a cada suscriptor en el `Set` `observers`. Mientras el cubo exista, ese conjunto mantiene vivo a cualquier observador que no se haya dado de baja, aunque la pantalla que lo creó ya haya desaparecido. En `useRubikCube`, cada ejecución del `useEffect` crea un `RefreshObserver` nuevo; sin la función de limpieza que llama a `unsubscribe`, quedarían suscritos observadores viejos (por ejemplo, en modo desarrollo de React, que monta y desmonta dos veces). El hook limpia sus propias suscripciones; cualquier otro cliente debe hacer lo mismo.
- **Comunicación indirecta.** Puede dificultar seguir el flujo si hay muchos observadores.
- **Orden de notificación.** Importa en la integración con React; por eso el hook suscribe `RefreshObserver` al final.
- **Notificación síncrona.** Un observador lento retrasa la operación que emitió el evento. Si un observador lanza una excepción, el bucle actual de `notify` puede impedir que los siguientes reciban ese evento.
- **Concurrencia.** En esta app, que corre en el hilo principal de JavaScript, no se implementa sincronización multihilo; en un entorno concurrente habría que proteger el estado compartido.
- **Estructura adicional.** Para un modelo pequeño, mantener eventos, interfaces y observadores añade más estructura que una llamada directa, así que el beneficio proviene de los múltiples consumidores presentes en esta aplicación.
