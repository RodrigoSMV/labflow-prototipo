# LabLink - Prototipo visual

LabLink es un prototipo web para validar una plataforma de gestion de ordenes entre clinicas dentales y laboratorios protesicos.

El objetivo actual no es tener una aplicacion final, sino una maqueta navegable y convincente para mostrar a dentistas y laboratorios, validar el flujo y decidir que construir despues.

## Estado actual

- Prototipo visual navegable en HTML, CSS y JavaScript.
- Sin backend real.
- Sin login real.
- Sin base de datos.
- Datos ficticios y estado local de frontend.
- Desplegado como sitio estatico en Render.

## Archivos principales

- `index.html`: archivo maestro y unica fuente editable del prototipo.
- `prototipo-clinica-laboratorio-dental.html`: copia sincronizada desde `index.html` para compatibilidad/demo.
- `outputs/index.html`: copia sincronizada desde `index.html`; no editar directamente.
- `outputs/prototipo-clinica-laboratorio-dental.html`: copia sincronizada desde `index.html`; no editar directamente.
- `assets/`: imagenes y recursos visuales usados por el prototipo maestro.
- `outputs/assets/`: copia sincronizada de recursos para demo/compatibilidad.
- `docs/contexto-lablink.md`: contexto de traspaso para continuar el proyecto en otro chat o carpeta.
- `docs/roadmap.md`: plan por etapas.
- `docs/decisiones.md`: decisiones de producto y alcance.
- `docs/validacion-usuarios.md`: guion y plantilla para validar el prototipo con dentistas y laboratorios.

## Fuente canonica y mantenimiento

Desde 2026-07-09, la fuente canonica es `index.html` en la raiz del proyecto.

Cualquier cambio futuro debe hacerse primero en `index.html`. Despues se deben sincronizar las copias secundarias solo para mantener demo, compatibilidad y despliegue alineados. No trabajar directamente sobre `outputs/` ni sobre copias duplicadas.

## Repositorio y despliegue

- GitHub: https://github.com/RodrigoSMV/labflow-prototipo
- Render: https://labflow-prototipo.onrender.com
- Rama principal: `main`
- Render debe usar `index.html` en la raiz del repositorio.
- `outputs/` queda como copia de apoyo/demo, no como fuente principal.

## Principio de producto

WhatsApp sirve para avisar. LabLink sirve para coordinar, registrar y confirmar la orden completa.

## Como continuar en un nuevo chat de Codex

1. Abrir un nuevo chat seleccionando la carpeta donde quedara el proyecto.
2. Pedir: "Lee `docs/contexto-lablink.md` y continua desde ahi".
3. Revisar `docs/roadmap.md` antes de agregar nuevas funciones.
4. Usar `docs/validacion-usuarios.md` para levantar feedback antes de agregar nuevas funciones.
5. Mantener el prototipo funcionando antes de cualquier migracion tecnica.


