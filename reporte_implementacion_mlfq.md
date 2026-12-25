# Implementación y evaluación de MLFQ en XV6

Universidad del Valle · Sistemas Operativos · 2026-2

## 1. Integrantes y contribuciones

| Integrante | Responsabilidades |
|---|---|
| Juan Pablo Gómez | Implementación del planificador MLFQ en `kernel/proc.c`, `kernel/proc.h` y `kernel/trap.c` (colas, quantums, descenso, recuperación de prioridad y desalojo); selección del planificador con `SCHEDULER` y `TRACE` en el `Makefile`; mensaje de arranque; integración de `user/mlfqtest.c`; primera parte del video. |
| Santiago Ruiz Vanegas | Trazas condicionales con `TRACE=1`; registro de tiempos de terminación en `mlfqtest`; preparación del entorno de medición (Vagrant y QEMU con `icount`); ejecución de las pruebas y captura de logs; comparación con RR; reporte; segunda parte del video. |

## 2. Entorno y versiones

| Elemento | Valor |
|---|---|
| Repositorio oficial de referencia | https://github.com/mit-pdos/xv6-riscv |
| Copia del grupo | https://github.com/JuanGomez0708/xv6-riscv-, rama `MLFQ` |
| Commit base del repositorio oficial | `fa2ddcb7ca87a77af579380a6eafd5aff163b44f` ("usertests: bound the zero-length pipe read regression test") |
| Sistema anfitrión de las mediciones | Windows 11, VirtualBox 7.2.20, Vagrant 2.4.9 |
| Sistema invitado | Ubuntu 24.04.3 LTS, kernel Linux 6.8.0-86, x86_64 |
| Compilador | `riscv64-linux-gnu-gcc` 13.3.0 (Ubuntu 13.3.0-6ubuntu2~24.04.2) |
| Emulador | QEMU 8.2.2 (`qemu-system-riscv64`) |
| CPU virtuales | 1 (`CPUS=1`) en todas las demostraciones y mediciones |

El commit final se entrega fuera de este reporte, como pide la sección 9.1 del enunciado.

## 3. Reglas y parámetros

| Parámetro | Valor |
|---|---|
| Colas | Q0 (alta), Q1 (media), Q2 (baja) |
| Quantum | 5, 10 y 15 ticks de CPU |
| Recuperación de prioridad | cada 100 ticks |
| Selección | `SCHEDULER=RR` (predeterminado) o `SCHEDULER=MLFQ` |
| Trazas | `TRACE=0` (predeterminado) o `TRACE=1` |

Correspondencia con la sección 3 del enunciado:

| Regla | Estado en la implementación |
|---|---|
| 3.2 Proceso nuevo al final de Q0 con consumo cero | Se cumple: `allocproc` pone `queue_level = 0` y `ticks_used = 0`; `kfork` y `userinit` lo encolan al final de Q0. |
| 3.2 Selección de la cola no vacía de mayor prioridad y RR dentro de cada cola | Se cumple: `scheduler` recorre Q0, Q1 y Q2 y toma la cabeza de la primera no vacía. |
| 3.3 Descenso al agotar 5 y 10 ticks; rotación en Q2 al agotar 15 | Se cumple: `mlfq_timer_tick` cuenta un tick por interrupción mientras el proceso está en `RUNNING` y, al llegar al quantum, sube el nivel (máximo Q2), reinicia el contador y llama a `yield`, que lo pone al final de su nueva cola. |
| 3.4 Bloqueo y despertar conservan nivel y consumo | Se cumple: `sleep` no modifica `queue_level` ni `ticks_used`; `wakeup` y `kkill` reinsertan al final de la misma cola. `exec` no toca estos campos. |
| 3.5 Recuperación cada 100 ticks del reloj del sistema | Cumplimiento parcial. Ver sección 8. |
| 3.6 Desalojo por prioridad en la siguiente interrupción | Cumplimiento parcial: el proceso de Q1 o Q2 cede la CPU si hay un proceso listo en Q0 y queda al frente de su cola, conservando nivel y consumo. No se revisa el caso de un proceso de Q2 frente a uno listo en Q1. |

## 4. Diseño e implementación

### Estructuras de datos

En [`kernel/proc.h`](kernel/proc.h) se agregaron a `struct proc`, solo cuando se compila con `SCHEDULER_MLFQ`:

```c
int queue_level;     // cola actual: 0, 1 o 2
int ticks_used;      // ticks de CPU consumidos en el nivel actual
int in_queue;        // 1 si el proceso está en alguna cola de listos
struct proc *next;   // siguiente proceso en la misma cola
```

En [`kernel/proc.c`](kernel/proc.c) las tres colas son listas enlazadas con cabeza y cola, protegidas por un spinlock propio:

```c
static const int mlfq_quantum[NQUEUES] = {5, 10, 15};
struct {
  struct spinlock lock;
  struct proc *head[NQUEUES];
  struct proc *tail[NQUEUES];
} mlfq;
```

### Funciones

| Función | Archivo | Finalidad |
|---|---|---|
| `mlfq_enqueue_tail`, `mlfq_enqueue_front` | [`kernel/proc.c`](kernel/proc.c#L27) | Insertar al final de la cola (llegada, despertar, fin de quantum) o al frente (proceso desalojado). `in_queue` evita insertar dos veces el mismo proceso. |
| `mlfq_dequeue`, `mlfq_remove` | [`kernel/proc.c`](kernel/proc.c#L61) | Sacar la cabeza de una cola; quitar un proceso concreto al liberarlo en `freeproc`. |
| `scheduler` | [`kernel/proc.c`](kernel/proc.c#L545) | Con MLFQ, toma la cabeza de la primera cola no vacía. Con RR conserva el recorrido original de la tabla de procesos. |
| `yield`, `wakeup`, `kkill`, `kfork`, `userinit` | [`kernel/proc.c`](kernel/proc.c#L646) | Encolan el proceso cuando pasa a `RUNNABLE`. |
| `mlfq_timer_tick` | [`kernel/proc.c`](kernel/proc.c#L890) | En cada interrupción del temporizador: cuenta la recuperación de prioridad, suma el tick al proceso en ejecución, aplica descenso o rotación al agotar el quantum y aplica el desalojo por prioridad. |
| `mlfq_priority_boost` | [`kernel/proc.c`](kernel/proc.c#L867) | Reconstruye Q0 con los procesos listos y reinicia los contadores. |
| `usertrap`, `kerneltrap` | [`kernel/trap.c`](kernel/trap.c) | Con MLFQ llaman a `mlfq_timer_tick` en lugar de `yield` ante la interrupción del temporizador. |

### Sincronización

- Toda operación sobre las colas se hace con `mlfq.lock` tomado.
- El orden de adquisición es `p->lock` y luego `mlfq.lock` (en `yield`, `wakeup` y `kkill`).
- `scheduler` suelta `mlfq.lock` antes de tomar `p->lock`, de modo que nunca tiene los dos en el orden contrario.
- `freeproc` saca el proceso de su cola antes de liberarlo, para que una cola no quede apuntando a una entrada `UNUSED`.

### Archivos modificados y nuevos

| Archivo | Tipo | Finalidad |
|---|---|---|
| [`Makefile`](Makefile) | Modificado | Variables `SCHEDULER` y `TRACE`, con valor predeterminado y error ante valores no reconocidos; `mlfqtest` en `UPROGS`. |
| [`kernel/proc.h`](kernel/proc.h) | Modificado | Campos de MLFQ en `struct proc`. |
| [`kernel/proc.c`](kernel/proc.c) | Modificado | Colas, planificador MLFQ, recuperación, desalojo y trazas. |
| [`kernel/trap.c`](kernel/trap.c) | Modificado | Llamada a `mlfq_timer_tick` en las interrupciones del temporizador. |
| [`kernel/defs.h`](kernel/defs.h) | Modificado | Declaración de `mlfq_timer_tick`. |
| [`kernel/main.c`](kernel/main.c) | Modificado | Mensaje de arranque con el planificador activo y sus parámetros. |
| [`user/mlfqtest.c`](user/mlfqtest.c) | Nuevo | Programa de prueba del enunciado, con una línea `termina` por cada hijo recogido. |
| [`evidencias/`](evidencias/) | Nuevo | Logs de la prueba con RR y MLFQ. |

No se agregaron archivos al kernel: las colas y las funciones del planificador están en `proc.c`, junto a la tabla de procesos que manipulan, y así no hay que exponer nuevas estructuras en `defs.h`.

### Trazas

Las trazas son llamadas a `printk` protegidas con `#if TRACE_ENABLED`. Con `TRACE=0` el preprocesador las elimina.

| Evento | Ubicación | Formato |
|---|---|---|
| Despacho | [`scheduler`, línea 570](kernel/proc.c#L570) | `[MLFQ] despacho: pid=4 cola=Q0` |
| Recuperación | [`mlfq_timer_tick`, línea 898](kernel/proc.c#L898) | `[MLFQ] priority boost (tick=263): todos los procesos vuelven a Q0` |
| Descenso | [`mlfq_timer_tick`, línea 911](kernel/proc.c#L911) | `[MLFQ] democion: pid=4 Q0 -> Q1 (agoto quantum de 5 ticks)` |
| Desalojo | [`mlfq_timer_tick`, línea 928](kernel/proc.c#L928) | `[MLFQ] desalojo: pid=10 (Q1) cede la CPU, hay un proceso listo en Q0` |

## 5. Compilación y ejecución

Todos los comandos se ejecutan desde la raíz del repositorio. Hay que correr `make clean` al cambiar `SCHEDULER` o `TRACE`, porque el `Makefile` no recompila solo al cambiar esas variables.

```bash
# Round Robin (valor predeterminado)
make clean
make qemu CPUS=1

# MLFQ sin trazas
make clean
make qemu CPUS=1 SCHEDULER=MLFQ

# MLFQ con trazas, guardando la consola
make clean
make qemu CPUS=1 SCHEDULER=MLFQ TRACE=1 QEMU="qemu-system-riscv64 -icount shift=4,sleep=off" 2>&1 | tee evidencia_mlfq.log

# RR con TRACE=1
make clean
make qemu CPUS=1 SCHEDULER=RR TRACE=1 QEMU="qemu-system-riscv64 -icount shift=4,sleep=off" 2>&1 | tee evidencia_rr.log

# Tiempos con TRACE=0
make clean
make qemu CPUS=1 SCHEDULER=MLFQ TRACE=0 QEMU="qemu-system-riscv64 -icount shift=4,sleep=off" 2>&1 | tee tiempos_mlfq.log
make clean
make qemu CPUS=1 SCHEDULER=RR TRACE=0 QEMU="qemu-system-riscv64 -icount shift=4,sleep=off" 2>&1 | tee tiempos_rr.log
```

Dentro de XV6 se ejecuta `mlfqtest 100`. Para salir de QEMU: `Ctrl-a` y luego `x`.

El planificador activo se identifica en el arranque:

```text
xv6 kernel is booting
Planificador activo: MLFQ (Q0=5, Q1=10, Q2=15, BOOST=100)
```

```text
xv6 kernel is booting
Planificador activo: RR (Round Robin original)
```

Un valor no reconocido detiene la construcción:

```text
$ make qemu CPUS=1 SCHEDULER=SJF
Makefile:92: *** Valor de SCHEDULER no reconocido: 'SJF'. Use SCHEDULER=RR o SCHEDULER=MLFQ.  Stop.
```

**Sobre `-icount`.** En la máquina virtual usada para medir, QEMU 8.2.2 con su reloj normal casi no entregaba la interrupción del temporizador mientras un proceso hacía cálculo: `mlfqtest 1000` tardaba 43 s reales y XV6 contaba 0 ticks, así que ningún planificador desalojaba. Con `-icount shift=4,sleep=off` el tiempo virtual avanza 16 ns por instrucción ejecutada; las interrupciones llegan con regularidad y las corridas son repetibles. La opción se pasa con la variable `QEMU`, sin modificar el `Makefile`.

## 6. Prueba

**Objetivo.** Ejecutar tres procesos de cálculo concurrentes con trabajo en proporción 1:2:4 y observar la alternancia en las colas, los descensos Q0 → Q1 → Q2, la rotación en Q2 y la recuperación de prioridad.

**Programa.** [`user/mlfqtest.c`](user/mlfqtest.c) es el código de referencia del enunciado. Solo se agregó, al final, una línea `termina trabajo=N pid=P ticks=T` cada vez que `wait` devuelve un hijo. Los tres hijos se liberan juntos con un único `write` de tres bytes en una tubería.

**Parámetro final.** `mlfqtest 100`: trabajo 1 = 100 unidades, trabajo 2 = 200, trabajo 3 = 400. El valor inicial de 100 ya cumple todas las condiciones de la sección 5.2, así que se conservó.

**Comportamiento esperado.** Los hijos entran a Q0, bajan a Q1 al consumir 5 ticks y a Q2 al consumir 10 más. En Q2 se turnan con quantum de 15. Cada recuperación devuelve a Q0 a los que siguen activos. Los tres terminan en orden de trabajo.

Las líneas citadas a continuación son de [`evidencias/evidencia_mlfq.log`](evidencias/evidencia_mlfq.log). Los hijos son los pid 4, 5 y 6; el pid 3 es el padre `mlfqtest`.

### 6.1 Alternancia entre hijos de igual prioridad

```text
63: [MLFQ] despacho: pid=4 cola=Q0
65: [MLFQ] despacho: pid=5 cola=Q0
67: [MLFQ] despacho: pid=6 cola=Q0
69: [MLFQ] despacho: pid=4 cola=Q1
71: [MLFQ] despacho: pid=5 cola=Q1
73: [MLFQ] despacho: pid=6 cola=Q1
```

En Q0 y en Q1 los hijos se ejecutan en el orden en que entraron a la cola: 4, 5, 6. **Se cumple** el Round Robin dentro de cada cola.

### 6.2 Descenso Q0 → Q1 y Q1 → Q2 de cada hijo

```text
64: [MLFQ] democion: pid=4 Q0 -> Q1 (agoto quantum de 5 ticks)
66: [MLFQ] democion: pid=5 Q0 -> Q1 (agoto quantum de 5 ticks)
68: [MLFQ] democion: pid=6 Q0 -> Q1 (agoto quantum de 5 ticks)
70: [MLFQ] democion: pid=4 Q1 -> Q2 (agoto quantum de 10 ticks)
72: [MLFQ] democion: pid=5 Q1 -> Q2 (agoto quantum de 10 ticks)
74: [MLFQ] democion: pid=6 Q1 -> Q2 (agoto quantum de 10 ticks)
```

Cada hijo baja de Q0 tras 5 ticks y de Q1 tras 10, sin interrupciones intermedias porque solo hay procesos de cálculo. **Se cumple.**

### 6.3 Rotación en Q2 por agotamiento del quantum

```text
75: [MLFQ] despacho: pid=4 cola=Q2
76: [MLFQ] despacho: pid=5 cola=Q2
77: [MLFQ] despacho: pid=6 cola=Q2
78: [MLFQ] despacho: pid=4 cola=Q2
```

Los tres hijos se turnan en Q2 y el pid 4 vuelve a ejecutarse después del 6. Entre las líneas 146 y 151, cuando solo queda el pid 6, se despacha seis veces seguidas desde Q2 entre dos recuperaciones (ticks 663 y 763). De esos 100 ticks, 15 los pasa en Q0 y Q1, y los 85 restantes coinciden con cinco turnos de 15 más uno de 10 que corta la recuperación. **Se cumple**, aunque la rotación se deduce de los despachos consecutivos: la traza de descenso solo se imprime cuando cambia el nivel, y en Q2 el nivel no cambia (ver sección 8).

### 6.4 Recuperación que afecta a hijos activos

```text
79: [MLFQ] priority boost (tick=263): todos los procesos vuelven a Q0
80: [MLFQ] democion: pid=4 Q0 -> Q1 (agoto quantum de 5 ticks)
82: [MLFQ] democion: pid=5 Q0 -> Q1 (agoto quantum de 5 ticks)
84: [MLFQ] democion: pid=6 Q0 -> Q1 (agoto quantum de 5 ticks)
```

Antes de la línea 79 los tres hijos estaban en Q2. Después de la recuperación vuelven a bajar desde Q0, lo que muestra que su nivel y su contador se reiniciaron. Las recuperaciones aparecen en los ticks 263, 363, 463, 563, 663 y 763, separadas exactamente por 100. **Se cumple** el efecto sobre los hijos activos; el criterio de conteo de los 100 ticks se discute en la sección 8.

### 6.5 Terminación de los tres hijos

```text
109: termina trabajo=1 pid=4 ticks=246
140: termina trabajo=2 pid=5 ticks=486
161: termina trabajo=3 pid=6 ticks=673
```

Los tres hijos terminan en orden de trabajo y el padre los recoge. **Se cumple.**

### 6.6 Comportamiento con RR

En [`evidencias/evidencia_rr.log`](evidencias/evidencia_rr.log) no aparece ninguna línea `[MLFQ]`: bajo RR no hay descensos ni recuperaciones. Los tres hijos terminan en los ticks 290, 481 y 673.

## 7. Comparación con RR

**Puntos de medición.** El padre registra `t_inicio = uptime()` justo antes del `write` que libera a los tres hijos, y `t_fin = uptime()` cada vez que `wait` devuelve un hijo. El tiempo informado es `t_fin - t_inicio`, en ticks. Se usa el mismo programa, el mismo parámetro, una CPU y `TRACE=0` con los dos planificadores.

Datos de [`evidencias/tiempos_rr.log`](evidencias/tiempos_rr.log) y [`evidencias/tiempos_mlfq.log`](evidencias/tiempos_mlfq.log), corrida `mlfqtest 100`:

| Trabajo | Unidades de cálculo | Tiempo en el sistema RR (ticks) | Tiempo en el sistema MLFQ (ticks) | Diferencia MLFQ − RR (ticks) |
|---|---|---|---|---|
| 1 | 100 (base) | 290 | 289 | −1 |
| 2 | 200 (2 × base) | 483 | 453 | −30 |
| 3 | 400 (4 × base) | 673 | 672 | −1 |

En esas mismas sesiones se ejecutaron también `mlfqtest 50` y `mlfqtest 200`, que quedaron en los logs. No se usan en la comparación porque el parámetro definido es 100; se dejan para no omitir corridas.

**Análisis.** El trabajo 3 termina prácticamente en el mismo tick con las dos políticas. Con una sola CPU y tres procesos que solo calculan, el último en terminar lo hace cuando la CPU completa las 700 unidades, sin importar cómo se repartieron los turnos.

La diferencia más clara es la del trabajo 2, que con MLFQ terminó 30 ticks antes. Con RR cada proceso cede la CPU en cada tick; con MLFQ, a los 15 ticks los tres están en Q2 con turnos de hasta 15 ticks, y cada recuperación les da una nueva pasada por Q0 y Q1. Con turnos más largos, un proceso al que le queda poco trabajo puede terminar dentro de un solo turno, en lugar de esperar varias rondas. El trabajo 1 casi no cambia (−1 tick): termina en un punto donde la diferencia en la longitud de los turnos no alcanza a notarse.

Como los tres procesos son igual de intensivos en CPU, MLFQ no tiene cómo distinguirlos: todos bajan a Q2 al mismo ritmo y el comportamiento se parece a un Round Robin con quantum de 15. Por eso las diferencias son pequeñas. Esta prueba no mide la ventaja principal de MLFQ, que aparece con procesos cortos o interactivos que llegan mientras corren los largos.

**Influencia de la instrumentación y del entorno.**
- Con `TRACE=1` los tiempos cambian (MLFQ: 246, 486 y 673), porque cada `printk` ejecuta instrucciones y con `icount` eso avanza el reloj virtual. Por eso la comparación usa `TRACE=0`.
- RR con `TRACE=1` dio 481 en el trabajo 2, contra 483 en la corrida de tiempos. Las dos corridas se hicieron en sesiones de arranque distintas: en la de tiempos se ejecutó antes `mlfqtest 50`, lo que cambia el punto de partida de los turnos.
- Los resultados dependen de `-icount shift=4`. Con otro valor cambia la duración de un tick medida en instrucciones.

## 8. Limitaciones y problemas conocidos

**Alcance de la prueba.** Solo se ejecutó la carga intensiva en CPU que pide el enunciado. Las reglas de bloqueo y despertar (3.4) se verifican por inspección del código, no con una prueba.

**Diferencias con la especificación.**

| Regla | Problema | Corrección propuesta |
|---|---|---|
| 3.5 Conteo de 100 ticks | `mlfq_timer_tick` usa un contador propio que solo avanza cuando la interrupción ocurre con un proceso en ejecución, no los 100 ticks del reloj del sistema contados desde el arranque. Por eso las recuperaciones caen en 263, 363… y no en múltiplos de 100. | Usar la variable global `ticks` y aplicar la recuperación cuando `ticks % 100 == 0`. |
| 3.5 Procesos bloqueados | `mlfq_priority_boost` reinicia nivel y contador también de los procesos en `SLEEPING`. | Reiniciar solo los procesos `RUNNABLE` y el que está en `RUNNING`. |
| 3.5 Orden de la nueva Q0 | Q0 se reconstruye recorriendo la tabla de procesos, no concatenando las antiguas Q0, Q1 y Q2 con el proceso en ejecución al final. En esta prueba coincide porque los pid 4, 5 y 6 ocupan posiciones consecutivas de la tabla. | Concatenar las listas en orden y agregar al final el proceso en ejecución. |
| 3.5 Nueva selección tras la recuperación | El proceso que estaba en ejecución sigue corriendo después de la recuperación, sin que se vuelva a seleccionar (línea 80 de la evidencia: el pid 4 baja de Q0 sin un nuevo despacho). | Llamar a `yield` después de la recuperación. |
| 3.5 Coincidencia de quantum y recuperación | La recuperación se aplica antes de contar el tick, y el tick se suma al contador ya reiniciado: el proceso en ejecución queda con 1 tick consumido en vez de 0. No hay descenso en ese tick, pero el orden es el inverso al pedido. | Sumar el tick primero, aplicar la recuperación y omitir el descenso en ese tick. |
| 3.6 Desalojo | Solo se revisa Q0. Un proceso de Q2 no cede ante uno listo en Q1. | Revisar todas las colas de nivel menor que el del proceso en ejecución. |
| 6.2 Contenido de las trazas | Faltan el tick, la política, el consumo acumulado y el motivo en cada evento; no se registran creación, salida de CPU, bloqueo, despertar ni terminación, y RR no tiene trazas. | Usar el formato `tick=… policy=… pid=… event=… from=… to=… used=… reason=…` e instrumentar `allocproc`, `sched`, `sleep`, `wakeup` y `kexit` en las dos políticas. |
| 6.4 Medición en el kernel | El tiempo se mide desde el programa de usuario con `uptime()`, entre la liberación de los hijos y el momento en que `wait` los devuelve. No se registran `t_creacion` y `t_terminacion` en el kernel. | Agregar a `struct proc` los ticks de creación (al pasar a `RUNNABLE` en `kfork`) y de terminación (al entrar en `kexit`), e imprimir el resumen en `kexit` también con `TRACE=0`. |

**Sincronización.** `mlfq_priority_boost` lee `p->state` sin tomar `p->lock`. Con una sola CPU y las interrupciones desactivadas dentro del manejador no se observan carreras, pero no es correcto con varias CPU, que el enunciado no exige.

**Entorno.** Las mediciones dependen de `-icount` en QEMU (sección 5). Sin esa opción, en la máquina virtual usada no se producían desalojos durante el cálculo.

## 9. Referencias y herramientas utilizadas

- Repositorio oficial XV6 RISC-V: https://github.com/mit-pdos/xv6-riscv
- Libro de XV6, capítulo de planificación: https://mit-pdos.github.io/xv6-riscv-book/sched.html
- OSTEP, capítulo de MLFQ: https://research.cs.wisc.edu/wind/OSTEP/cpu-sched-mlfq.pdf
- `user/mlfqtest.c`: código de referencia del enunciado.
- Claude Code (modelo Claude Opus 5.5), usado por Santiago Ruiz para: escribir las trazas condicionales y las líneas `termina` de `mlfqtest`; diagnosticar el problema del temporizador de QEMU y proponer `-icount`; automatizar las ejecuciones con `expect` y capturar los logs; comparar la implementación con el enunciado para la sección 8; y redactar este reporte. Las ejecuciones y los valores de las tablas salen de los logs de `evidencias/`.
- En la rama `prompt-1-mlfq` está documentada la exploración previa de MLFQ con Claude Opus 5.5, correspondiente a la tarea anterior.

## 10. Video de sustentación

https://drive.google.com/file/d/1puWOiYhqTtO95r8Hxy3cxQ0HkvBuBDn3/view?usp=sharing

Primera parte (0:00–6:23): Juan Pablo Gómez, implementación del planificador. Segunda parte (6:23–12:29): Santiago Ruiz Vanegas, selección en compilación, trazas, prueba y comparación con RR.
