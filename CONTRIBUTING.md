# Guía de Contribución

## Reglas del conglomerado

- Colocar repositorios de referencia identificados dentro de `know/` del bloque funcional correspondiente.
- Reservar `expected/` para futuros repositorios de confección propia dentro de cada bloque.
- Mantener el conglomerado como un árbol autónomo y autocontenido.

## Antiespagueti y automatización KISS

- Mantener cada bloque (`01`..`16`) enfocado en su propia función; evitar mezclar responsabilidades cruzadas.
- Preferir scripts cortos, legibles y de un solo propósito antes que automatizaciones complejas o genéricas.
- Declarar rutas y parámetros de forma explícita; evitar rutas fijas ajenas o estados ocultos.
- Fallar pronto ante error (`set -euo pipefail`) y registrar fallos en `stderr` o ficheros de log sin ocultarlos.
- Probar cambios en rutas temporales limpias antes de consolidar en el repositorio.

## Submódulos y cambios

- Registrar cada submódulo en `.gitmodules` con ruta (`path`) y origen (`url`) claros.
- Verificar el estado de submódulos antes de consolidar cambios en el repo padre.
- No incluir secretos, credenciales ni artefactos temporales en los *commits*.

## Patrón obligatorio de mensajes de *commit*

~~~text
<tipo>(<bloque-o-repo>): <resumen-imperativo-corto>

Bloque: <01..16_nombre | repo-padre>
Ámbito: <know | expected | repo-padre | config>
Cambio: <descripción concisa del cambio>

Author-Identity: jsalmoralp <jsalmoralp@gmail.com>
Blocks-Touched: <01..16 | none>
Submodules-Status: <unchanged | added | updated | none>
~~~

## Activación de *hooks* locales

~~~bash
git config core.hooksPath .githooks
~~~
