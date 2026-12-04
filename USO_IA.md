# Uso de IA

## Herramientas
- Claude (chat): orientación, explicación de conceptos y ejemplos de código.
- Gemini: autocompletado.

## Para qué la usé
- Entender el contexto del negocio y qué representa cada tabla de SAP B1.
- Aprender conceptos: tablas de hechos vs. diccionarios, llaves,
  joins con verificación de filas, duplicados por llave.
- Ejemplos de código en pandas que ejecuté y adapté
  (función revisar_llave, revisión de duplicados, separación de stock).

## Lo que hice yo
- La ficha de datos (diccionario) de las 9 tablas, a mano.
- Elegí la llave de cada tabla.
- Encontré y expliqué que las 11,180 "llaves repetidas" del detalle
  de facturas son normales (18,386 − 7,206).
- Investigué los 246 duplicados del inventario y propuse que son
  unidades promocionales, por su costo unitario de Q0.01.

## Qué corregí o aprendí de la IA
- Mi primera llave de inventario incluía sum_Stock y GrupoArticulo:
  entendí por qué una cantidad nunca va en una llave (esconde duplicados).
- No borrar nulos y duplicados a ciegas: investigar, decidir y documentar.

## Decisión personal
Al avanzar me di cuenta de que me faltaban bases de pandas. Preferí
entender a fondo la Parte A antes que entregar todo sin poder explicarlo.