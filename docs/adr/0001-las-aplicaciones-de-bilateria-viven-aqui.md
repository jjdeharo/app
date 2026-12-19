# 1. Las aplicaciones de bilateria.org viven aquí

Fecha: 2026-12-18 · Estado: aceptado

## Contexto

Unas sesenta páginas de las que reúne Escuela Bilateria seguían en el hosting de bilateria.org, sin historial de cambios.
Juanjo pidió pasarlas a GitHub y dejar allí solo una redirección, que se borrará a los seis meses.

## Decisión

- Van a este repositorio, que ya servía en `jjdeharo.github.io/app/`, con la misma ruta que tenían en
  `bilateria.org/app/`. Cambian solo `Parejas Aleatorias.html` (`utils_clas/parejas-aleatorias.html`), `aeim`
  (`estudio/asistente/`), `docs/bilateria/clave-dicotomica-insectos.html` (en la raíz) y los tres subdominios:
  `batexe` (`batexego/`), `latex` (`formulas-latex/`) y `capython` (`python/`).
- bilateria.org responde con una redirección 301, con reglas en los `.htaccess`, hasta el **18 de junio de 2027**.
- Los accesos a las aplicaciones de Gemini eran un programa en PHP que contaba las visitas; aquí son una página que
  redirige, sin contador.
- `.nojekyll`: sin él, GitHub Pages no sirve los archivos de eXeLearning cuyo nombre empieza por `_`.

## Alternativas descartadas

- Un repositorio por aplicación, como el ajedrez o el Voronoi: demasiados para páginas de un solo archivo.
- `jjdeharo/bilateria`: es una copia antigua, con versiones que ya no se usan.

## Lo que se queda en bilateria.org

El blog, que es WordPress, y lo que necesita un servidor: Vilamussol, los contadores, los datos de Temps a Montflorit y
el campus de Vibe Coding Educativo.

## Evidencia

El primer commit del traslado lleva los archivos tal como estaban. Comparadas una a una con las de bilateria.org en
Chromium de escritorio y Firefox de móvil, las páginas dan el mismo contenido y los mismos errores (ninguno).

En el mismo traslado se corrigieron ocho aplicaciones de matemáticas que daban soluciones falsas (los cuatro de signo,
tres de monotonía y las derivadas compuestas). Cada solución se comparó con un cálculo numérico independiente: de 200
ejercicios de cada una, las versiones antiguas de signo y monotonía fallaban entre 67 y 179; las corregidas, ninguno.

El mismo día se trajeron después tres que seguían en otras carpetas de bilateria.org: `probabilidad/probabilidad_basica.html`,
`mat/funciones/domini_app.html` y `mat/sector-circular.html`. La de probabilidad preguntaba imposibles (14 caras con 5
monedas) y las dos primeras podían repetir la opción correcta y dar una de ellas por mala; ahora las cuatro opciones son
siempre distintas (300 y 400 ejercicios comprobados aparte, sin fallos). El sector circular solo se movía con el ratón.

## Accesos a Gemini retirados (18-12-2026)

Se quitaron cinco, porque Gemini o Gemini Notebook ya hacen de serie algo muy parecido y los enlaces dependen de que Google
los mantenga. Las aplicaciones siguen en Gemini, por si hay que recuperar alguna:

| Aplicación | Estaba en | Enlace |
|---|---|---|
| Asistente de estudio inteligente | `estudio/asistente/` | https://gemini.google.com/share/b61767f00f15 |
| Tutor IA | `estudio/tutor_ia_estudio/` | https://gemini.google.com/share/1828179f8c3c |
| Tutor socrático | `estudio/socrates/` | https://gemini.google.com/share/5b43890edb62 |
| Tutor del teorema de Bayes | `probabilidad/bayes/` | https://gemini.google.com/share/92e2f1578085 |
| Tutor de diseño experimental | `bio/ia_de/` | https://gemini.google.com/share/aef20dff5464 |

Siguen los tres juegos y los formularios de Google, que hacen algo que un chat no da hecho.

## Páginas borradas (19-12-2026)

- `bilateria/biomas-terrestres.html`: ocho fichas breves y un botón que abría Grok. Era el ejemplo de un artículo del blog
  (entrada 2855), que ahora enseña una captura en lugar del enlace.
- `pruebas/poema-app.html`: solo abría un chatbot con un prompt, y nadie la enlazaba.
- `utils_infor/localStorage-tester-completo.html`: comprobaba si el navegador guarda datos. Solo la enlazaba el Laboratorio,
  ya descontinuado.

Quedan en el historial. En bilateria.org responden 410 desde ese día, sin esperar a junio.

También se retira el curso «Programació en Python» (`python/`, antes capython.bilateria.org), de 4.º de ESO y en catalán.
Juanjo dejó la decisión al agente. En los registros de bilateria.org, del 19-10 al 19-12-2026, casi todas sus visitas son
de robots, y ninguna página ni artículo suyo lo enlaza, salvo la Escuela. La guía de LaTeX y BatexeGo, mirados igual, sí se
usan. El curso se puede recuperar del historial, con su archivo de eXeLearning (`python/capython.elp`).

## De otros repositorios (19-12-2026)

`utils_infor/generador_enlaces_google.html` viene de `jjdeharo/labia`, donde era lo único que quedaba. Aquel repositorio deja
una redirección hasta el 18-06-2027 y está archivado.
