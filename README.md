# patitas_amor

# Motor Patitas · Días 1–3

Motor de la clínica veterinaria Patitas, hecho con estructuras de datos propias en JavaScript.

## Novedades de la v0.2

- **Cola de turnos (FIFO)** con nodos: encolar y desencolar en tiempo constante.
- **Recepción con urgencias:** dos colas; las urgencias pasan primero y dentro de cada tipo se respeta el orden de llegada.
- **Deshacer y rehacer** en los historiales clínicos con dos pilas (LIFO).
- **Simulación de la mañana del sábado** con reporte de atención, tiempos de espera y promedios.
- Validación: llamar al siguiente con la sala vacía muestra un mensaje y no rompe el programa.

## Estructura

```
patitas-motor/
├── src/
│   ├── Nodo.js             (Día 1)
│   ├── ListasEnlazada.js    (Día 1)
│   ├── RegistroClinico.js  (Día 1)
│   ├── Cola.js             MiniReto 5
│   ├── Recepcion.js        MiniReto 6
│   ├── Pila.js             MiniReto 7
│   ├── Editor.js           MiniReto 7
│   └── simulacion.js       MiniRetos 6 y 8
├── pruebas/
│   ├── cola.js             Pruebas de la cola
│   ├── comparacion.js      Cola vs arreglo con 100.000 turnos
│   └── editor.js           Secuencia de deshacer / rehacer
├── bitacora.md
└── README.md
```

## Cómo ejecutar

Necesitas tener Node.js instalado. Desde la carpeta del proyecto:

```bash
node src/simulacion.js        # la mañana completa con su reporte
node pruebas/cola.js          # pruebas de la cola
node pruebas/comparacion.js   # medición con 100.000 turnos
node pruebas/editor.js        # deshacer y rehacer
```

Día 1: `node src/reporte.js`, `node pruebas/nodos.js`, `node pruebas/listas.js`.
La pila integrada usa nodos y la simulación salta entre eventos.

## Día 3: recursividad

- `node src/catalogo.js`: catálogo jerárquico, búsqueda, rutas y precios.
- `node src/pruebasRecursividad.js`: comparación de recorridos iterativos y recursivos, incluida la prueba de 100.000 nodos.
- Se conserva una única clase de lista enlazada y el nodo original (`dato`).
- La prueba grande captura el posible desbordamiento de la pila de llamadas.
- Pendiente: contrastar con el enunciado completo del Día 3 y completar la bitácora.
