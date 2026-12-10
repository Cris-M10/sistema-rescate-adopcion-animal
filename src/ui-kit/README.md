# Design System · UI Kit — Refugio Patitas

Librería de componentes de interfaz reutilizables del **Sistema de Control de Rescate y
Adopción**, construida con **CSS3 puro** (variables, modelo de cajas y selectores avanzados).

- `index.html` — catálogo de demostración con todos los componentes.
- `style.css` — hoja de estilos del kit (tokens + componentes).

## Uso rápido

1. Enlaza la hoja de estilos en tu página:

   ```html
   <link rel="stylesheet" href="style.css">
   ```

2. Usa las clases de componente:

   ```html
   <button class="btn btn--primary">Guardar caso</button>
   ```

## Tokens (en `:root`)

| Variable | Valor | Uso |
|---|---|---|
| `--color-primary` | `#cdf564` | Color de marca / acciones principales |
| `--color-secondary` | `#5b8def` | Información y enlaces |
| `--color-success` | `#4ade80` | Éxito |
| `--color-warning` | `#fbbf24` | Advertencia |
| `--color-danger` | `#f87171` | Error / acciones destructivas |
| `--font-base` / `--font-heading` | system-ui / serif | Tipografía de cuerpo y títulos |
| `--space-1 … --space-8` | escala 8 px | Espaciado |
| `--radius-sm/md/lg/full` | 6–999 px | Bordes redondeados |
| `--shadow-sm/md/lg` | — | Sombras |

## Componentes

### Botones
```html
<button class="btn btn--primary">Primario</button>
<button class="btn btn--secondary">Secundario</button>
<button class="btn btn--danger">Peligro</button>
```
Modificadores: `.btn--sm` (compacto). Estados `:hover`, `:focus-visible`, `:active` y `[disabled]` incluidos.

### Formularios
```html
<div class="field">
  <label class="field__label" for="x">Etiqueta</label>
  <input class="input" id="x" type="text">
  <span class="field__hint">Ayuda</span>
</div>
```
También `.select`, `.textarea`, `.check` (checkbox/radio) y `.field__error`.

### Tarjetas
```html
<article class="card">
  <div class="card__media">🐕</div>
  <div class="card__body">
    <h3 class="card__title">Luna</h3>
    <p class="card__text">Descripción…</p>
    <div class="card__footer">
      <span class="badge badge--alta">Alta</span>
    </div>
  </div>
</article>
```

### Badges
Urgencia: `.badge--alta`, `.badge--media`, `.badge--baja`.
Estado: `.badge--tratamiento`, `.badge--adopcion`, `.badge--adoptado`, `.badge--liberado`.

### Alertas
```html
<div class="alert alert--success" role="status">
  <div><p class="alert__title">Título</p>Mensaje.</div>
</div>
```
Variantes: `.alert--success`, `.alert--warning`, `.alert--danger`, `.alert--info`.

## Accesibilidad y responsive

- Foco visible con `:focus-visible` en todos los controles.
- Etiquetas asociadas a los campos (`label[for]`), roles `status`/`alert` en alertas.
- Contraste alto sobre fondo oscuro.
- Layout fluido con Grid/Flexbox y ajuste a una columna en pantallas pequeñas.
- Respeta `prefers-reduced-motion`.
