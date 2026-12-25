# Los 3 agentes de VideoCreation

Cada agente es una **sesión de Claude** con un solo trabajo. Tú decides cuándo se pasa de uno a otro.

| | Agente (nombre de la sesión) | Dónde corre | Qué hace | Qué te entrega |
|---|---|---|---|---|
| 💡 | **1 · Ideas** | Nube | Busca temas, comprueba los datos y escribe el brief | Lista de ideas y `docs/briefs/<slug>.md` |
| 🎬 | **Videos Gen PC** | Tu PC (GPU) | Guion, dibujos, voz y render | El vídeo y el texto para publicar |
| ✅ | **3 · Validador** | Tu PC | Revisa el vídeo ya renderizado; no lo modifica | `✅ OK` o `❌ CORREGIR` con la lista de fallos |

```
💡 1 · Ideas  ──▶  TÚ eliges  ──▶  🎬 Videos Gen PC  ──▶  ✅ 3 · Validador  ──▶  TÚ publicas
                                          ▲                      │
                                          └───── ❌ CORREGIR ─────┘
```

## Qué escribir en cada uno

| Quieres… | Sesión | Escribe |
|---|---|---|
| Ideas nuevas | 1 · Ideas | `Dame 5 ideas sobre <tema>` |
| Preparar una para producir | 1 · Ideas | `Prepara la 3` |
| Hacer el vídeo | Videos Gen PC | `PRODUCIR <slug>` (la línea exacta te la da Ideas) |
| Revisarlo | 3 · Validador | `VALIDAR <slug>` o `Valida el último` |
| Arreglarlo | Videos Gen PC | Pega la lista `❌ CORREGIR <slug>` |

La validación es **opcional**: si no la pides, el vídeo se entrega sin pasar por ella.

## Quién toca qué

| | Escribe en | No toca |
|---|---|---|
| Ideas | `ideas.md`, `docs/briefs/`, `docs/estilos-referencia.md` (rama `claude/agente-ideas`) | Código, guiones, renders |
| Videos Gen PC | `videos/`, `src/`, `out/` en tu PC | — |
| Validador | Solo `out/review/<slug>/` en tu PC | Guiones, código, vídeos, git |

Este repo es **público**: ningún agente sube material interno o confidencial.

Instrucciones completas: [1-ideas.md](1-ideas.md) · [2-generador.md](2-generador.md) · [3-validador.md](3-validador.md)
