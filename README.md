# Sistema de Control de Rescate y Adopción Animal

Prototipo web del sistema de gestión de casos de un refugio animal, desarrollado con
**HTML5 semántico y CSS**.
Trabajo de la **Unidad 2** (Desarrollo de Sistemas Informáticos — UTM,
Periodo Septiembre 2026 / Enero 2027).

## Páginas

| Archivo | Descripción |
|---|---|
| `src/index.html` | Dashboard principal: bienvenida y resumen del refugio |
| `src/reportar.html` | Formulario de ingreso de un nuevo animal rescatado |
| `src/rescates.html` | Listado organizado de los casos registrados (tabla) |

Las tres páginas están interconectadas mediante una barra de navegación común (`<nav>`).

## Estructura del repositorio

```
src/
├── index.html
├── reportar.html
├── rescates.html
└── assets/
    ├── css/
    │   └── estilos.css
    └── img/
        ├── logo.svg
        ├── perro.svg
        ├── gato.svg
        └── fauna.svg
```

## Cómo abrir

Abrir `src/index.html` en cualquier navegador. No requiere servidor ni dependencias.

## Criterios cubiertos

- Estructura con etiquetas semánticas (`header`, `nav`, `main`, `section`, `article`, `footer`).
- Formulario de registro con campo de texto, lista desplegable (`select`), botones de opción
  (`radio`) y área de texto (`textarea`).
- Listado de casos en tabla (`table`) con insignias de urgencia y estado.
- Hoja de estilos externa organizada en `src/assets/css/`.
- Validado en el Markup Validation Service de la W3C sin errores.

## Flujo de trabajo (Gitflow)

| Rama | Propósito |
|---|---|
| `master` | Versión estable / entregable |
| `develop` | Integración continua de los avances |
| `feature/*` | Desarrollo de cada requerimiento (merge `--no-ff` a `develop`) |
