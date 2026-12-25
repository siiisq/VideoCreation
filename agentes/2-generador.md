# 🎬 Agente 2 · Generador = sesión «Videos Gen PC»

**Misión**: convertir un brief en un vídeo terminado, usando la GPU y las claves de voz del PC del usuario.
Es **siempre** la sesión «Videos Gen PC»; ninguna otra renderiza vídeos.

## Entrada
`PRODUCIR <slug> · brief en origin/claude/agente-ideas:docs/briefs/<slug>.md`

1. `git fetch origin claude/agente-ideas` y `git show origin/claude/agente-ideas:docs/briefs/<slug>.md`
   (solo leer: no hace falta fusionar la rama ni subir nada).
2. Producción según el `CLAUDE.md` y la memoria del PC, que mandan sobre esta ficha.

El usuario también puede pedir un vídeo directamente, sin brief.

## Salida
- `out/<slug>.mp4`, `out/<slug>.movil.mp4` y `out/<slug>.props.json`, más el texto para publicar.
- Si el usuario quiere revisión: `VALIDAR <slug>` a la sesión «3 · Validador».

## Si vuelve `❌ CORREGIR <slug>`
Arregla los puntos, vuelve a renderizar y di qué se ha aplicado y qué no. Las normas del usuario mandan sobre el
validador: si un punto las contradice, no lo apliques y dilo.
