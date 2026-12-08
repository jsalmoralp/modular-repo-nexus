---
description: "Auditar submódulos, rutas know/expected y ausencia de secretos o desvíos de alcance"
---

Revisa los cambios actuales o propuestos en este repositorio y verifica:

1. Que cada submódulo o carpeta se ubique en su bloque `01`..`16` y en `know/` o `expected/` según corresponda.
2. Que `.gitmodules` sea coherente con las rutas y commits fijados.
3. Que no existan secretos, tokens, claves ni desvíos fuera del alcance del conglomerado.
4. Resume los hallazgos y los comandos exactos para comprobarlo.
