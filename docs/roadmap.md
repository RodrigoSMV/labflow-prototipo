# Roadmap - LabLink

Este roadmap separa validacion visual, formalizacion del proyecto y construccion tecnica real.

## Etapa 1 - Prototipo validable actual

Objetivo: mostrar la idea a dentistas y laboratorios sin construir backend.

Estado: en curso.

Incluye:

- Interfaz navegable.
- Nueva orden de laboratorio.
- Odontograma interactivo.
- Adjuntos simulados.
- Aviso por WhatsApp.
- Link navegable a orden compartible dentro del prototipo.
- Vista laboratorio.
- Odontograma reflejado visualmente en la orden compartible.
- Respaldo imprimible / guardable como PDF desde la orden.
- Optimizar experiencia mobile.

No incluye:

- Login real.
- Base de datos.
- Backend.
- Chat interno.
- Estados reales del laboratorio.
- Trazabilidad juridica o clinica.

## Etapa 2 - Validacion con usuarios

Objetivo: probar si el flujo se entiende y si resuelve un dolor real.

Documento operativo: `docs/validacion-usuarios.md`.

Preguntas a validar:

- El dentista entiende rapidamente como crear una orden?
- El laboratorio entiende que debe abrir el link y no responder todo por WhatsApp?
- El odontograma aporta valor o complica?
- Que adjuntos son imprescindibles?
- Que datos faltan para una orden real?
- Que accion esperaria el laboratorio al recibir una orden?
- Que partes sobran en esta etapa?

Resultado esperado:

- Lista priorizada de cambios.
- Flujo minimo validado.
- Definicion de MVP.

## Etapa 3 - Formalizacion liviana

Objetivo: convertir el prototipo en proyecto ordenado sin reescribirlo.

Acciones:

- Mantener README y docs actualizados.
- Documentar decisiones de producto.
- Separar backlog en "ahora", "despues" y "app real".
- Mantener deploy estable en Render.
- Evitar agregar complejidad tecnica antes de validar.

## Etapa 4 - Preparacion de app real

Objetivo: decidir si conviene migrar a una arquitectura de aplicacion.

Senales para migrar:

- Necesidad de guardar ordenes reales.
- Necesidad de usuarios y permisos.
- Necesidad de historial.
- Necesidad de estados reales.
- Necesidad de adjuntos persistentes.
- Necesidad de compartir links reales y seguros.

Posible stack futuro:

- Frontend: React o similar.
- Backend: API simple.
- Base de datos: Postgres o similar.
- Archivos: almacenamiento externo.
- Deploy: Render, Vercel u otro servicio.

## Etapa 5 - MVP operativo

Objetivo: primera version funcional para pruebas controladas.

Funciones candidatas:

- Crear orden real.
- Guardar orden.
- Subir adjuntos.
- Link compartible real.
- Confirmacion de recepcion.
- Solicitud de informacion faltante.
- Propuesta de nueva fecha.
- Historial basico de cambios.


