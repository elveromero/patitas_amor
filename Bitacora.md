# Bitácora · Sesión 8 · Pilas y colas

## MiniReto 5 · La sala de espera: una cola de turnos

### Dibujo de la cola (frente y final)

Encolar Lola, Toby y Mía, y luego desencolar una vez:

```
encolar(Lola)
  frente → [Lola] ← final
           ↓
          null

encolar(Toby)
  frente → [Lola] → [Toby] ← final
                       ↓
                      null

encolar(Mía)
  frente → [Lola] → [Toby] → [Mía] ← final
                               ↓
                              null

desencolar()  → sale Lola
  frente → [Toby] → [Mía] ← final
                      ↓
                     null
```

Solo se mueve la referencia `frente`, nadie más se desplaza.

### Medición: 100.000 turnos (`node pruebas/comparacion.js`)

| Implementación      | Tiempo (3 ejecuciones)       |
|---------------------|------------------------------|
| Cola con nodos      | 48,8 ms · 31,5 ms · 24,8 ms  |
| Arreglo push/shift  | 833,6 ms · 814,2 ms · 818,4 ms |

La cola con nodos fue unas **25 veces más rápida**.

### Complejidad

| Operación   | Cola con nodos | Arreglo (push / shift) |
|-------------|----------------|------------------------|
| encolar     | O(1)           | O(1) con `push`        |
| desencolar  | O(1)           | O(n) con `shift`       |
| verFrente   | O(1)           | O(1)                   |
| tamanio     | O(1)           | O(1)                   |

**¿Por qué la diferencia?** `shift()` saca el primer elemento del arreglo y
luego tiene que **correr una posición a todos los demás** (el que estaba en la
posición 1 pasa a la 0, el de la 2 a la 1, etc.). Si hay n elementos, son n
movimientos: O(n). En la cola con nodos, desencolar solo cambia
`frente = frente.siguiente`; no importa si hay 5 o 100.000 turnos, siempre es
un paso: O(1).

---

## MiniReto 6 · Urgencias primero

### Cálculo a mano (antes de programar)

Reglas: 1 consultorio, 20 min por atención, urgencias primero, orden de llegada dentro de cada tipo, solo se atiende a quien ya llegó.

| Momento | ¿Quién espera?                          | Pasa   | Por qué                           |
|---------|-----------------------------------------|--------|-----------------------------------|
| 8:00    | Toby                                    | Toby   | Es el único                       |
| 8:20    | Max (G), Luna (U), Simón (G)            | Luna   | Es urgencia                       |
| 8:40    | Max (G), Simón (G), Kira (U), Nala (G)  | Kira   | Es urgencia                       |
| 9:00    | Max, Simón, Nala, Rocky (U, llega 9:00) | Rocky  | Urgencia que acaba de llegar      |
| 9:20    | Max, Simón, Nala                        | Max    | Sin urgencias: el que llegó primero |
| 9:40    | Simón, Nala                             | Simón  | Llegó antes que Nala              |
| 10:00   | Nala                                    | Nala   | Es la única                       |

| Mascota | Tipo     | Llegada | Atención | Espera |
|---------|----------|---------|----------|--------|
| Toby    | General  | 8:00    | 8:00     | 0      |
| Luna    | Urgencia | 8:10    | 8:20     | 10     |
| Kira    | Urgencia | 8:25    | 8:40     | 15     |
| Rocky   | Urgencia | 9:00    | 9:00     | 0      |
| Max     | General  | 8:05    | 9:20     | 75     |
| Simón   | General  | 8:20    | 9:40     | 80     |
| Nala    | General  | 8:40    | 10:00    | 80     |

- Promedio urgencias: (10 + 15 + 0) / 3 = **8,33 min**
- Promedio generales: (0 + 75 + 80 + 80) / 4 = **58,75 min**

### Comparación con el programa

El resultado de `node src/simulacion.js` **coincide** con el cálculo a mano
(mismo orden, mismas horas y mismos promedios).

Caso delicado que hay que cuidar (Rocky a las 9:00):
- **Síntoma posible:** Rocky llega justo cuando el consultorio queda libre y
  podría quedar después de Max.
- **Causa:** si en un minuto el programa llama al siguiente *antes* de
  registrar las llegadas de ese mismo minuto, Rocky todavía no está en la cola.
- **Cómo lo evita el programa:** en cada minuto primero se registran las
  llegadas y después se llama al siguiente.

---

## MiniReto 7 · Deshacer y rehacer: la pila

**Decisión de integración:** la `Pila` usa nodos con referencia al tope, para apilar y desapilar en O(1) sin redimensionar arreglos.

### Traza de la secuencia (`node pruebas/editor.js`)

| Paso | Acción     | Historial de Toby | Pila deshacer (tope a la derecha)  | Pila rehacer            |
|------|------------|-------------------|------------------------------------|-------------------------|
| 1    | agregar A  | [A]               | [agregar A]                        | []                      |
| 2    | agregar B  | [A, B]            | [agregar A, agregar B]             | []                      |
| 3    | eliminar A | [B]               | [agregar A, agregar B, eliminar A] | []                      |
| 4    | deshacer   | [A, B]            | [agregar A, agregar B]             | [eliminar A]            |
| 5    | deshacer   | [A]               | [agregar A]                        | [eliminar A, agregar B] |
| 6    | rehacer    | [A, B]            | [agregar A, agregar B]             | [eliminar A]            |
| 7    | agregar C  | [A, B, C]         | [agregar A, agregar B, agregar C]  | [] ← se vació           |
| 8    | rehacer    | [A, B, C]         | [agregar A, agregar B, agregar C]  | [] → no hace nada       |

En el paso 7, la acción nueva vació la pila de rehacer; por eso el paso 8 no
hace nada. Deshacer y rehacer con las pilas vacías muestran un mensaje y no
fallan.

---

## MiniReto 8 · Patitas v0.2: tabla de estructuras

| Estructura        | Principio   | Uso en Patitas                                   | Operaciones principales                                   |
|-------------------|-------------|--------------------------------------------------|-----------------------------------------------------------|
| `ListaEnlazada`   | Secuencial  | Historial de atenciones de cada mascota          | agregar al final O(1) · insertarEn O(n) · eliminarEn O(n) · buscar O(n) |
| `RegistroClinico` | —           | Guarda un historial (lista) por mascota          | obtenerHistorial O(1)                                     |
| `Cola`            | FIFO        | Turnos de la sala de espera                      | encolar O(1) · desencolar O(1) · verFrente O(1)           |
| `Recepcion`       | FIFO + prioridad | Dos colas: urgencias y generales            | registrarLlegada O(1) · llamarSiguiente O(1)              |
| `Pila`            | LIFO        | Pilas de deshacer y rehacer                      | apilar O(1) · desapilar O(1) · verTope O(1)               |
| `Editor`          | LIFO (2 pilas) | Corregir errores en los historiales           | agregar O(1) esperado · eliminar O(n) · deshacer O(n) · rehacer O(n) |

> Eliminar, deshacer y rehacer pueden ser O(n) porque usan la lista enlazada, que
> tiene que recorrer nodos hasta la posición. Las pilas en sí son O(1).

### Error simulado en la mañana

Al terminar la atención de Luna, la recepcionista la registró en el historial
de Toby. Se detectó, se corrigió con `deshacer()` y se registró en el
historial de Luna. Al final, las siete atenciones quedan en el historial
correcto.

Medición adicional del proyecto integrado: cola 21.626 ms; arreglo 496.869 ms (una ejecución; depende del equipo). Las mediciones anteriores proceden del ZIP original.
