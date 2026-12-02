# Changelog

Todos los cambios notables de este proyecto se documentan en este archivo.
Formato basado en [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/);
versiones según [SemVer](https://semver.org/lang/es/).

## [2027-A.0] - 2026-12-02

### Agregado

- **antipatrones**: srand en bucles, EOF en char y comparaciones encadenadas; mapa con gaff, taxonomía y ejemplos antes/después (QoL #919, #921, #940) (`733b6d1`)

### Cambiado

- **reglas**: consultas de tree-sitter para los antipatrones sintácticos y recorridos sin recursión (ola R4) (`87cc509`)
- **detector**: partir auditar_archivo en reglas por tipo de nodo con un despachador (N-SPUNK-01) (`decd473`)
- **cli**: tomar el contrato de línea de comandos y los textos en español de yutani (N-ECO-14) (`65e67bf`)

### Corregido

- **mensajes**: unificar términos con el apunte (lazo, tiempo límite, falla) (`5b06f1a`)
- **syntax**: compatibilidad con Python 3.11 sin comillas anidadas en f-strings (`3a69f8a`)
- **detector**: matriz de concordancia con dueno unico por regla y calibracion AP017 (`1f54c69`)
- **cli**: un archivo que no existe es un error de uso (N-ECO-18) (`a2833a0`)

### Documentación

- **readme**: actualizar información de contacto (`149c801`)
- **readme**: regenerar la referencia de comandos (`e78cd2f`)
- **readme**: códigos de salida y salida JSON en la referencia generada (N-ECO-09) (`7c4875d`)
- **manual**: instalar desde git y no desde la ruta local del docente (N-ECO-21) (`93c5262`)
- **readme**: referencia generada de requisitos por sistema y comandos (N-ECO-09) (`0a8f515`)

### Mantenimiento

- **deps**: actualizar pin de yutani a 6e42d7ab (`26c618a`)
- **deps**: apuntar yutani a INGCOM-UNRN (`cb58556`)
- **windows**: tope de 20 minutos para el job de Windows (`7ec2477`)
- **workflows**: actualizar setup-uv a v7 para soporte nativo de Node 24 (`09bbb7e`)
- **mypy**: tipos del paquete sin errores y exigidos en el CI (`41ac46c`)
- **ruff**: reglas B (bugbear, sin B008) corregidas y exigidas en el CI (`c4f7245`)
- **imports**: quitar los imports sin usar y exigirlo en el CI (ruff F401, N-ECO-08) (`c804f4b`)
- **deps**: sube yutani a cf49348 (problemas de YAML en español) y alinea fijaciones (`b70c5f6`)
- **deps**: subir yutani a 31f79c9 (taxonomía común de hallazgos) (`e89e414`)
- **windows**: el job de Windows pasa a ser bloqueante (N-ECO-10) (`3a514e2`)
- **deps**: subir yutani a 4b99a42 (N-ECO-14) (`c6a6bef`)
- probar en Windows con MSYS2 UCRT64, por ahora como informativo (N-ECO-10) (`45af7d0`)

## [0.2.0] - 2026-09-28

Primera versión con registro de cambios; lo anterior está en el historial de git.

### Agregado

- **cli**: cumplir el contrato de línea de comandos de LINEAMIENTOS §3.2 (N-ECO-04) (`529fd9f`)

### Documentación

- agregar el texto de la licencia GPL-3.0-or-later que declara pyproject (N-ECO-06) (`72fbbaf`)
- incorporar manual de uso integral y referencia tecnica (spunkmeyer) (`ec9cbd2`)

### Mantenimiento

- **calidad**: verificar errores de Python y dependencias vulnerables (N-ECO-08, N-ECO-13) (`82dd500`)
