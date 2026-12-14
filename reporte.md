# Práctica XV6 

* Juan Pablo Gomez 2518949
* Santiago Ruiz Vanegas 2177804
* Repositorio (Fork): https://github.com/JuanGomez0708/xv6-riscv-



## 1. Preparación del repositorio y el entorno

### 1.1 Sistema operativo y commit inicial
* Versión de Linux: Ubuntu 26.04.1 LTS (Resolute Raccoon)
* Identificador del commit inicial: `fa2ddcb7ca87a77af579380a6eafd5aff163b44f`

# 1.2 Herramientas de compilación y emulación
* Compilador cruzado: `riscv64-linux-gnu-gcc` versión 15.2.0
* Emulador: qemu-system-riscv64 versión 10.2.1
* Automatización de compilación: GNU Make versión 4.4.1

![Versiones del entorno y herramientas](images/Punto_1.png)


## 2. Compilar y ejecutar XV6

### 2.1 Evidencia de XV6 operativo
Luego de compilar el código fuente con make qemu e iniciar el sistema operativo en qemu, se ejecutaron los comandos ls y cat README La siguiente imagen demuestra que el kernel arranca correctamente, monta su sistema de archivos y responde a comandos de usuario en el shell:

![XV6 operativo ejecutando ls y cat](images/Punto_2.png)

### 2.2 Ejecución con una sola CPU virtual
Para estudiar la planificación de procesos sobre un único procesador y evitar el paralelismo real entre múltiples núcleos, se ejecutó XV6 limitando la máquina virtual a una sola CPU mediante el parámetro `CPUS=1` en el comando de compilación y arranque:

![Uso de una sola CPU](images/Punto_2.2.png)

```bash
make CPUS=1 qemu
```

## 3. Investigación del planificador original de XV6

### 3.1 Algoritmo de planificación por defecto y evidencia de comportamiento
XV6 implementa un algoritmo de planificación **Round-Robin (turno circular)** expropiativo y sin niveles de prioridad. Todos los procesos listos (`RUNNABLE`) tienen la misma jerarquía y reciben turnos sucesivos de ejecución mediante interrupciones periódicas del temporizador (*timer interrupts*).

Al ejecutar procesos concurrentes sobre una única CPU virtual (`make CPUS=1 qemu`), se comprueba que ningún proceso monopoliza el procesador de forma indefinida: cada vez que ocurre una interrupción del reloj, el kernel suspende temporalmente al proceso activo, lo devuelve al estado listo y entrega la CPU al siguiente proceso `RUNNABLE` disponible en la tabla de procesos, repartiendo el tiempo de cómputo de manera equitativa.

### 3.2 Archivo y función donde se selecciona el siguiente proceso
La selección del siguiente proceso se realiza en el archivo **`kernel/proc.c`**, dentro de la función `scheduler(void)` (líneas 429–469). Esta función ejecuta un bucle infinito por cada CPU que recorre secuencialmente el arreglo global de procesos (`proc[NPROC]`) y elige el primer proceso cuyo estado sea `RUNNABLE`:

```c
// Archivo: kernel/proc.c 
void
scheduler(void)
{
  struct proc *p;
  struct cpu *c = mycpu();

  c->proc = 0;
  for (;;) {
    // Habilita y deshabilita interrupciones para evitar interbloqueos
    intr_on();
    intr_off();

    int found = 0;
    for (p = proc; p < &proc[NPROC]; p++) {
      acquire(&p->lock);
      if (p->state == RUNNABLE) {
        // Cambia el estado del proceso elegido y transfiere el contexto de CPU
        p->state = RUNNING;
        c->proc = p;
        swtch(&c->context, &p->context);

        mycpu()->intena = 0;

        // El proceso cedió la CPU; se limpia el puntero activo
        c->proc = 0;
        found = 1;
      }
      release(&p->lock);
    }
    if (found == 0) {
      asm volatile("wfi");
    }
  }
}
```

## Trazas del planificador MLFQ y comparación con Round Robin

### Trazas condicionales (`TRACE=1`)

Las trazas están en `kernel/proc.c`, dentro de bloques `#if TRACE_ENABLED`. Con `TRACE=0` el preprocesador las elimina, así que el kernel queda igual que sin ellas. Se registran cuatro eventos:

| Evento | Dónde se imprime | Formato |
|---|---|---|
| Despacho | `scheduler()`, justo antes de `swtch` | `[MLFQ] despacho: pid=4 cola=Q0` |
| Democión | `mlfq_timer_tick()`, cuando `ticks_used` llega al quantum | `[MLFQ] democion: pid=4 Q0 -> Q1 (agoto quantum de 5 ticks)` |
| Priority boost | `mlfq_timer_tick()`, cada 100 ticks | `[MLFQ] priority boost (tick=487): todos los procesos vuelven a Q0` |
| Desalojo | `mlfq_timer_tick()`, proceso en Q1/Q2 con Q0 no vacía | `[MLFQ] desalojo: pid=10 (Q1) cede la CPU, hay un proceso listo en Q0` |

A `user/mlfqtest.c` se le agregó una línea por cada hijo que termina, con los ticks transcurridos desde que se liberan los tres trabajos (`uptime()`). Así se obtiene el orden de finalización y el tiempo de retorno de cada trabajo.

### Entorno de medición

Las pruebas se corrieron en Ubuntu 24.04 (VM de VirtualBox) con `riscv64-linux-gnu-gcc` 13.3 y QEMU 8.2.2. En esa VM, con el reloj normal de QEMU, la interrupción de timer casi no llegaba mientras un proceso estaba en un ciclo de CPU: `mlfqtest 1000` tardaba 43 s reales y xv6 contaba 0 ticks, de modo que ningún planificador desalojaba a nadie. Para tener ticks reales y resultados repetibles se usó el modo `icount` de QEMU, en el que el tiempo virtual avanza según las instrucciones ejecutadas (16 ns por instrucción con `shift=4`):

```bash
make clean && make qemu CPUS=1 SCHEDULER=RR             QEMU="qemu-system-riscv64 -icount shift=4,sleep=off"
make clean && make qemu CPUS=1 SCHEDULER=MLFQ TRACE=0   QEMU="qemu-system-riscv64 -icount shift=4,sleep=off"
make clean && make qemu CPUS=1 SCHEDULER=MLFQ TRACE=1   QEMU="qemu-system-riscv64 -icount shift=4,sleep=off"
```

Con esta configuración los resultados son deterministas: la corrida de MLFQ con trazas dio los mismos ticks que la corrida sin trazas (118, 234 y 336 para `mlfqtest 50`). Los logs completos están en `logs/rr.log`, `logs/mlfq.log` y `logs/mlfq_trace.log`.

### Transiciones observadas con `TRACE=1`

Fragmento de `mlfqtest 50` (trabajos de 50, 100 y 200 unidades):

```text
[MLFQ] despacho: pid=4 cola=Q0
[MLFQ] democion: pid=4 Q0 -> Q1 (agoto quantum de 5 ticks)
[MLFQ] despacho: pid=5 cola=Q0
[MLFQ] democion: pid=5 Q0 -> Q1 (agoto quantum de 5 ticks)
[MLFQ] despacho: pid=6 cola=Q0
[MLFQ] democion: pid=6 Q0 -> Q1 (agoto quantum de 5 ticks)
[MLFQ] despacho: pid=4 cola=Q1
[MLFQ] democion: pid=4 Q1 -> Q2 (agoto quantum de 10 ticks)
[MLFQ] despacho: pid=5 cola=Q1
[MLFQ] democion: pid=5 Q1 -> Q2 (agoto quantum de 10 ticks)
[MLFQ] despacho: pid=6 cola=Q1
[MLFQ] democion: pid=6 Q1 -> Q2 (agoto quantum de 10 ticks)
[MLFQ] despacho: pid=4 cola=Q2
[MLFQ] despacho: pid=5 cola=Q2
[MLFQ] despacho: pid=6 cola=Q2
[MLFQ] despacho: pid=4 cola=Q2
[MLFQ] priority boost (tick=487): todos los procesos vuelven a Q0
[MLFQ] democion: pid=4 Q0 -> Q1 (agoto quantum de 5 ticks)
...
termina trabajo=1 pid=4 ticks=118
...
termina trabajo=2 pid=5 ticks=234
...
termina trabajo=3 pid=6 ticks=336
```

Los tres hijos bajan Q0 → Q1 → Q2 tras consumir 5 y 10 ticks, y en Q2 se turnan con quantum de 15. Los boosts aparecen en los ticks 487, 587, 687, 788, 888 y 988, cada 100 ticks de ejecución. Después de cada boost los procesos vuelven a recorrer Q0 y Q1 antes de caer otra vez en Q2.

Para provocar el desalojo se lanzó `mlfqtest 50 &` y, con los hijos ya en Q1/Q2, se ejecutaron `echo hola` y `ls`. Los procesos nuevos entran a Q0 y el que estaba corriendo en Q1 cede la CPU en el siguiente tick:

```text
[MLFQ] despacho: pid=10 cola=Q1
[MLFQ] desalojo: pid=10 (Q1) cede la CPU, hay un proceso listo en Q0
[MLFQ] despacho: pid=2 cola=Q0
[MLFQ] despacho: pid=12 cola=Q0
[MLFQ] despacho: pid=10 cola=Q1
[MLFQ] desalojo: pid=10 (Q1) cede la CPU, hay un proceso listo en Q0
[MLFQ] despacho: pid=12 cola=Q0
...
hola
```

### Resultados de `mlfqtest` (CPUS=1)

Tiempo de retorno de cada trabajo en ticks, medido desde que se liberan los tres hijos. El trabajo 1 es el corto, el 2 tiene el doble de unidades y el 3 el cuádruple.

| Base | Trabajo | Unidades | RR (ticks) | MLFQ (ticks) | Diferencia |
|---|---|---|---|---|---|
| 50 | 1 | 50 | 146 | 118 | −19.2 % |
| 50 | 2 | 100 | 241 | 234 | −2.9 % |
| 50 | 3 | 200 | 337 | 336 | −0.3 % |
| 100 | 1 | 100 | 290 | 289 | −0.3 % |
| 100 | 2 | 200 | 483 | 453 | −6.2 % |
| 100 | 3 | 400 | 673 | 672 | −0.1 % |
| 200 | 1 | 200 | 578 | 502 | −13.1 % |
| 200 | 2 | 400 | 963 | 921 | −4.4 % |
| 200 | 3 | 800 | 1346 | 1345 | −0.1 % |

En los dos planificadores el orden de finalización fue trabajo 1, trabajo 2, trabajo 3.

### Análisis

El trabajo 3, el más largo, termina prácticamente en el mismo tick con RR y con MLFQ. Era de esperarse: con una sola CPU y tres procesos que solo hacen cálculo, la cantidad total de trabajo es la misma, y el último en terminar lo hace cuando la CPU completó las 350, 700 o 1400 unidades, sin importar cómo se repartieron los turnos.

Donde sí hay diferencia es en los trabajos cortos. Con MLFQ el trabajo 1 terminó hasta un 19 % antes (base 50) y el trabajo 2 entre un 3 % y un 6 % antes. La ganancia sale de dos lados: en Q2 el quantum es de 15 ticks en vez de 1, así que un trabajo que está por terminar tiene más probabilidad de completarse dentro de su turno; y después de cada boost los procesos vuelven a pasar por Q0 y Q1, donde el orden de turnos cambia. Como los tres procesos son igual de intensivos en CPU, MLFQ no tiene forma de distinguirlos: al cabo de 15 ticks todos están en Q2 y el comportamiento se parece a un RR de quantum más largo. Eso explica que con base 100 la mejora del trabajo 1 sea casi nula, porque depende de dónde cae su última unidad de trabajo respecto a los turnos de 15 ticks y a los boosts.

La ventaja clara de MLFQ aparece con los procesos cortos o interactivos que llegan mientras hay trabajos largos corriendo. En la prueba con `echo hola` y `ls`, esos procesos entraron a Q0 y desalojaron de inmediato al hijo que estaba en Q1, así que se ejecutaron antes que cualquier trabajo largo. En RR esos mismos comandos entran al final de la ronda y reciben la CPU un tick de cada cuatro, igual que los procesos de cálculo. Los trabajos largos pagan ese costo con más cambios de contexto, pero el priority boost cada 100 ticks garantiza que ninguno se quede sin CPU.
