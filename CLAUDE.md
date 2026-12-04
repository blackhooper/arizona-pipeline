# Reglas del repo arizona-pipeline

Este repo es **público**: solo flujos de GitHub Actions. No escribir aquí (archivos, commits, issues ni PR) nada privado: datos de clientes, tokens, rutas internas ni detalles de los repos privados.

- Toda acción nueva del proyecto va aquí (minutos gratis), nunca en los repos privados. Los flujos no imprimen la salida de los scripts.
- No usar runners grandes (se cobran aun en repos públicos). Si cambia un flujo, actualizar el `README.md`.
- Nunca pegar tokens ni claves; los secrets viven solo en GitHub.
- Nada sin fuente; lo no comprobado se dice en el PR.
- Claude fusiona sus propios PRs a `main` una vez verificados; si algo sale mal, se revierte.
- Al empezar cualquier tarea, seguir el protocolo de coordinación y revisar los issues con tu etiqueta en el `CLAUDE.md` del repo principal (privado). Las coordinaciones no se escriben en issues de este repo.
