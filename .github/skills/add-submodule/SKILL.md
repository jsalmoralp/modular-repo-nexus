---
name: add-submodule
description: "Procedimiento para incorporar o actualizar un submódulo en un bloque del conglomerado"
---

# Alta o actualización de submódulos

1. Elegir el bloque (`01_compute_hardware` .. `16_product_and_app_satellites`) y la subcarpeta (`know/` para referencias conocidas o `expected/` para repositorios de confección propia).
2. Registrar el submódulo con `git submodule add <url> <bloque>/{know,expected}/<nombre>`.
3. Comprobar `git submodule status` y que `.gitmodules` no contenga rutas ambiguas ni desvíos fuera del conglomerado.
