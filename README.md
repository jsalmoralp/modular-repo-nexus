# Conglomerate Repos

Repositorio contenedor de submódulos y piezas organizados por función, con `know/` (referencias ya identificadas) y `expected/` (futuros repositorios de confección propia).

## Bloques

- `01_compute_hardware`
- `02_context_and_profiling`
- `03_reverse_engineering`
- `04_math_formal_logic`
- `05_orchestration_workflows`
- `06_evaluation_and_git`
- `07_memory_and_state`
- `08_mesh_transports_gateways`
- `09_sandboxing_isolation`
- `10_physical_and_simulation`
- `11_ui_and_addons`
- `12_desktop_dotfiles_launchers`
- `13_extensions_packs_and_media`
- `14_ops_panels_and_deploy`
- `15_cybersec_and_labs`
- `16_product_and_app_satellites`

## Submódulos

~~~bash
git clone --recurse-submodules <url-del-repositorio>
git submodule update --init --recursive
~~~

Árbol independiente y autocontenido.
