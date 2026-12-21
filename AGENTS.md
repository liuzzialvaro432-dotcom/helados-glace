# Helados Glacé

Leé `CLAUDE.md` y `README.md` antes de editar. El proyecto principal está en `glace/`; la extensión de Chrome en `src/` solo se toca si se pide.

## Pedir revisión

Antes de dar por terminado un cambio importante (pedidos, precios, datos de productos, publicación), pedí que otro agente lo revise. Lo revisa la tarea `revisor` del buzón de agentes de Alvaro, que mira los PR abiertos de este repo cada 2 horas en días laborables.

1. Trabajá en tu propia rama y abrí un pull request.
2. En esa rama creá el archivo `.buzon/revision.md` con esta cabecera:

```
---
tipo: peticion
de: <tu nombre, solo letras, números, . _ ->
programa: cursor    # o claude, o codex
ronda: 1
que_comprobar: <qué tiene que mirar el revisor, en una línea>
---

<contexto opcional: qué cambiaste y por qué>
```

3. El revisor responde con un comentario en el PR: `OK` o `REVISAR` con los hallazgos.
4. Si es `REVISAR`: corregí, y en el mismo `.buzon/revision.md` cambiá `ronda: 1` por `ronda: 2`. Sin ese cambio no lo vuelve a mirar.
5. Si la ronda 2 sigue en `REVISAR`, pará: decide Alvaro.

No mergees vos el PR; eso lo decide Alvaro. No borres `.buzon/revision.md` hasta que el PR esté cerrado. No escribas claves ni tokens en ese archivo.
