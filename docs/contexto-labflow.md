# Contexto de traspaso - LabFlow

Fecha de traspaso: 2026-07-09

## Que es LabFlow

LabFlow es un prototipo visual de una plataforma para centralizar la comunicacion entre clinicas dentales y laboratorios protesicos.

El problema que busca resolver es que hoy muchas ordenes de laboratorio se gestionan de forma dispersa: WhatsApp, llamadas, correos, fotos sueltas, radiografias separadas, archivos 3D, papeles y mensajes sin trazabilidad.

LabFlow propone que la orden viva en una plataforma simple y que WhatsApp se use solo como canal de aviso.

## Usuarios principales

- Dentista o clinica dental: crea la solicitud, adjunta antecedentes, selecciona piezas dentales y comparte el aviso.
- Laboratorio protesico: recibe un link a la orden completa, revisa antecedentes y confirma o solicita informacion.

## Flujo conceptual actual

1. La clinica completa una nueva orden de laboratorio.
2. La orden incluye datos del paciente, dentista, laboratorio, tipo de trabajo, material, color, fecha requerida, observaciones, odontograma y adjuntos.
3. LabFlow genera una vista compartible de la orden.
4. WhatsApp envia un aviso breve con resumen y link simulado.
5. Al abrir el link, el laboratorio ve la orden completa dentro de LabFlow.
6. El laboratorio puede simular acciones: confirmar recepcion, proponer otra fecha o solicitar informacion faltante.

## Funciones ya implementadas en el prototipo

- Dashboard principal.
- Nueva orden de laboratorio.
- Formulario visual de solicitud.
- Adjuntos simulados con previsualizacion.
- Odontograma interactivo con nomenclatura FDI.
- Seleccion multiple de piezas dentales.
- Actualizacion automatica del campo "Pieza / zona".
- Chips de piezas seleccionadas.
- Vista de trabajos.
- Detalle de trabajo.
- Vista laboratorio / orden compartible.
- Panel de aviso por WhatsApp.
- Mensaje de WhatsApp con resumen y link simulado.
- Simulacion visual de clic en el link de WhatsApp.
- Botones simulados para el laboratorio.
- Diseno optimizado para mobile.
- Logo y marca LabFlow.

## Decisiones importantes

- WhatsApp no debe ser el repositorio principal de la orden.
- La orden completa debe vivir en LabFlow.
- El prototipo sigue siendo estatico; no hay backend real.
- No se debe agregar login todavia.
- No se debe agregar chat interno todavia.
- No se debe agregar linea de tiempo, estados avanzados o barra de progreso hasta una etapa posterior.
- La prioridad actual es validar claridad, utilidad y percepcion profesional.

## Archivos relevantes

En esta carpeta de trabajo:

- `outputs/index.html`
- `outputs/prototipo-clinica-laboratorio-dental.html`
- `outputs/assets/`
- `README.md`
- `docs/roadmap.md`
- `docs/decisiones.md`

En el clon conectado a GitHub dentro de esta sesion:

- `work/github-push-labflow/index.html`
- `work/github-push-labflow/prototipo-clinica-laboratorio-dental.html`
- `work/github-push-labflow/assets/`

## Repositorio y sitio publico

- Repositorio GitHub: https://github.com/RodrigoSMV/labflow-prototipo
- Rama: `main`
- Sitio Render: https://labflow-prototipo.onrender.com
- Ultimo commit funcional conocido antes del traspaso: `65a9397` - `Simular link de orden en WhatsApp`

## Instruccion para continuar en un nuevo chat

Pedir al nuevo chat:

> Lee `docs/contexto-labflow.md`, `docs/roadmap.md` y `docs/decisiones.md`. Luego revisa la estructura del proyecto y dime si esta lista para continuar sin programar todavia.

## Recomendacion

No reescribir el prototipo desde cero. Primero ordenar el proyecto, documentar decisiones y seguir validando con usuarios. La migracion a una app formal deberia hacerse solo cuando se necesiten usuarios reales, persistencia de datos, permisos, historial o integracion con envio real.

