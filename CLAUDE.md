# Reglas para editar este sitio

Sitio académico de Pablo Muñoz. Todo vive en `index.html` (estilos y scripts incluidos). No hay paso de compilación.

## Escritura

- Todo el texto visible del sitio va en inglés.
- No usar punto y coma (`;`) en la prosa. Separar en dos oraciones o usar coma.
- No usar guiones dobles (`--`) ni rayas largas (`—`) en texto nuevo. Usar coma, punto o paréntesis.
- Frases cortas y directas, sin relleno ni adjetivos promocionales.
- No inventar datos. Fechas, coautores, nombres de pila, revistas o lugares que no estén confirmados se preguntan antes de publicar.
- Si algo se completa por inferencia (por ejemplo un nombre de pila), decirlo al usuario para que lo verifique.

## Formato por sección

**Talks y Posters**
- Orden: más reciente primero.
- Fecha: `Month<br/>Year` en inglés, mes completo.
- Autores: `Apellido Nombre`, separados por coma. El nombre propio va subrayado: `<u>Muñoz Pablo</u>`.
- Título entre comillas y con punto final.
- Lugar con la bandera del país al final.

**Publications**
- Grupos: Published, Submitted, In Preparation.
- Autores en formato de cita: `B. Kaltenbacher, <strong>P. Muñoz</strong>`.
- Título en `<em>`. Si hay arXiv, enlace al final: `<a href="https://arxiv.org/abs/XXXX" ...>arXiv:XXXX</a>`.
- Al pasar un paper de un grupo a otro, sacarlo del grupo anterior.

**Teaching**
- Orden: más reciente primero.
- Curso de ejercicios: `Nombre del curso, Exercises`.

## Figuras

- Todo texto dentro de una figura en inglés (títulos, ejes, leyendas, barras de color).
- Si la figura original tiene texto en español, regenerarla desde una copia del script en el scratchpad. No modificar el script ni la figura originales.
- Nombre de archivo: `research-<tema>.png` en la raíz del repo.
- Cada imagen lleva `alt` descriptivo y un pie corto en `.research-caption`.
- El pie debe describir lo que la figura muestra de verdad. Revisar el script de origen si hay duda.
- Al reemplazar una imagen, borrar el archivo viejo con `git rm` si ya no se usa.

## Matemáticas

- KaTeX ya está cargado. Inline con `\( ... \)`, en bloque con `\[ ... \]`.
- Ecuaciones largas se parten en varias líneas para que quepan en pantalla.

## Estilo y código

- Usar los colores definidos en `:root` (`var(--accent)`, `var(--muted)`, `var(--line)`, `var(--text)`). No colores sueltos.
- Elementos interactivos accesibles: `<button>` con `aria-expanded` y `aria-controls`.
- Reusar las clases existentes (`.pub-item`, `.talk-item`, `.teaching-row`, `.research-figure`) antes de crear nuevas.

## Verificación antes de publicar

- Cambios visuales: captura con Firefox headless en escritorio (1300 px) y teléfono (400 px). Comprobar que no haya scroll horizontal de la página.
- Borrar los archivos de prueba (`preview_*.html`) antes del commit.

## Git

- Commit directo a `main` con el mensaje `Update index.html`, y push sin preguntar.
- Hacer `git pull` antes de editar, el sitio también se edita desde GitHub.
