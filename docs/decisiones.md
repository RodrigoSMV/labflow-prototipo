# Decisiones de producto - LabLink

## Decision 1 - WhatsApp como aviso, no como repositorio

WhatsApp se usara solo para avisar al laboratorio que existe una nueva orden.

La orden completa debe vivir en LabLink.

Razon:

- Evita que la informacion quede dispersa.
- Permite mostrar adjuntos y datos completos en un solo lugar.
- Prepara el camino para trazabilidad, confirmaciones e historial.

## Decision 2 - Prototipo estatico por ahora

El prototipo actual no tendra backend, login ni base de datos.

Razon:

- La prioridad es validar el flujo y la percepcion de valor.
- Aun no se sabe que funciones son imprescindibles para usuarios reales.
- Mantenerlo simple permite iterar rapido.

## Decision 3 - Mobile primero

La experiencia debe funcionar bien en celular.

Razon:

- Muchos odontologos podrian revisar o enviar antecedentes desde el telefono.
- WhatsApp vive naturalmente en mobile.
- La demo debe ser facil de mostrar en reuniones o conversaciones informales.

## Decision 4 - Odontograma simple, clinico y funcional

El odontograma no busca ser perfecto anatomica o clinicamente en esta etapa.

Debe:

- Usar nomenclatura FDI.
- Permitir seleccionar una o varias piezas.
- Actualizar el campo "Pieza / zona".
- Sentirse profesional, no decorativo.

## Decision 5 - No agregar complejidad antes de validar

Se posponen:

- Login.
- Chat interno.
- Linea de tiempo.
- Estados avanzados de laboratorio.
- Barra de progreso.
- Backend.
- Base de datos.

Razon:

- El foco actual es validar el concepto: solicitud clara, aviso por WhatsApp y orden completa en LabLink.

## Decision 6 - `index.html` raiz como fuente canonica

Desde 2026-07-09, el archivo maestro del prototipo es `index.html` en la raiz del proyecto.

Las demas copias HTML deben tratarse como derivadas:

- `prototipo-clinica-laboratorio-dental.html`
- `outputs/index.html`
- `outputs/prototipo-clinica-laboratorio-dental.html`
- copias equivalentes dentro de `github-push-labflow/`

Razon:

- La version de raiz contiene el flujo actualizado donde WhatsApp solo avisa y la orden compartible vive en LabLink.
- Evita seguir trabajando sobre versiones antiguas o divergentes.
- Mantiene Render alineado con el archivo que debe servir desde la raiz del repositorio.

Regla de mantenimiento:

- Editar primero `index.html` raiz.
- Despues sincronizar las copias secundarias necesarias.
- No usar `outputs/` como fuente editable principal.


