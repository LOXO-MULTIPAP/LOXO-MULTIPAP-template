# Guía rápida de renv

[renv](https://rstudio.github.io/renv/) guarda las versiones exactas de los paquetes de R de tu proyecto en un archivo, `renv.lock`. Cualquier persona puede instalar esas mismas versiones y obtener los mismos resultados.

## El flujo en un vistazo

```mermaid
flowchart TD
    A["1. renv::init()<br/>(una vez, al empezar)"] --> B["2. Trabajar con normalidad<br/>install.packages(...)"]
    B --> C["3. renv::snapshot()<br/>(guarda versiones en renv.lock)"]
    C --> D["4. Subir a GitHub<br/>renv.lock, renv/activate.R, .Rprofile"]
    D --> E["5. Otra persona clona el repo<br/>y ejecuta renv::restore()"]
    E --> F["Mismo entorno,<br/>mismos resultados"]
    C -.->|"¿instalas o actualizas paquetes?"| B
```

## Paso a paso

| Paso | Quién | Comando | Qué hace |
|---|---|---|---|
| 1 | Autor/a | `renv::init()` | Crea una librería de paquetes propia del proyecto y el archivo `renv.lock`. Solo una vez. |
| 2 | Autor/a | `install.packages("dplyr")` | Instala paquetes como siempre; quedan dentro del proyecto. |
| 3 | Autor/a | `renv::snapshot()` | Actualiza `renv.lock` con las versiones actuales. Hazlo siempre antes de una release. |
| 4 | Autor/a | `git add renv.lock renv/activate.R .Rprofile` | Sube a GitHub los archivos de renv (la carpeta `renv/library/` ya está excluida en `.gitignore`). |
| 5 | Quien reproduce | `renv::restore()` | Instala exactamente las versiones de `renv.lock`. |
| – | Cualquiera | `renv::status()` | Comprueba si `renv.lock` y los paquetes instalados coinciden. |

## Errores habituales

- **Olvidar `renv::snapshot()`** antes de publicar: `renv.lock` no refleja los paquetes que realmente usaste.
- **Subir la carpeta `renv/library/`**: no hace falta (y pesa mucho); basta con `renv.lock`.
- **Versión de R distinta**: `renv.lock` registra la versión de R usada; indícala también en *Requirements* del README.

## Para saber más (viñetas oficiales)

- [Introduction to renv](https://rstudio.github.io/renv/articles/renv.html)
- [Collaborating with renv](https://rstudio.github.io/renv/articles/collaborating.html)
- [Using renv with Docker](https://rstudio.github.io/renv/articles/docker.html)
