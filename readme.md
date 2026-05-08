┌─────────────────────────────────────────────┐
│                 HEADER                      │
│              (Logo + Título)                │
├─────────────┬───────────────────────────────┤
│             │                               │
│   NAVBAR    │           SECTION             │
│  (Menú)     │        (Contenido)            │
│             │                               │
├─────────────┴───────────────────────────────┤
│                 FOOTER                      │
│            (Información legal)              │
└─────────────────────────────────────────────┘
<!-- regla de oro .......no tan de oro...-->
┌─────────────────────────────────────────────────────────┐
│                    GRID vs FLEXBOX                      │
├───────────────────┬─────────────────────────────────────┤
│      GRID         │           FLEXBOX                   │
├───────────────────┼─────────────────────────────────────┤
│ 2 DIMENSIONES     │ 1 DIMENSIÓN                         │
│ (filas Y columnas)│ (fila O columna)                    │
│                   │                                     │
│ Para LAYOUT       │ Para COMPONENTES                    │
│ (estructura)      │ (elementos internos)                │
│                   │                                     │
│ Ej: Página        │ Ej: Menú, tarjetas, formulario      │
│ completa          │                                     │
└───────────────────┴─────────────────────────────────────┘
<!-- referencia del ejemplor de flexbox -->
<!-- Tarjeta de referencia rápida -->
<style>
    .tarjeta-flex {
        background: #2d3748;
        color: white;
        padding: 20px;
        border-radius: 10px;
        font-family: monospace;
        font-size: 12px;
    }
</style>

<div class="tarjeta-flex">
    <h3>🎯 FLEXBOX EN 5 LÍNEAS</h3>
    <pre>
/* CONTENEDOR PADRE */
display: flex;
flex-direction: row | column;
justify-content: center | space-between;
align-items: center;
flex-wrap: wrap;
gap: 20px;

/* ELEMENTOS HIJOS */
flex: 1;           /* Ocupa espacio disponible */
align-self: center; /* Alineación individual */
order: 1;          /* Cambiar orden */
    </pre>
</div>