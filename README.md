> **SPLIT LAYOUT (2026-12-25).** This project was split into three sibling repositories:
> `src-inkscape-typography-plugin` (extension, install.sh, PKGBUILD, LICENSE/COPYING), `doc-inkscape-typography-plugin` (this one:
> README and LaTeX manual) and `test-inkscape-typography-plugin` (unit tests and a root CMakeLists.txt that runs them
> with ctest). Old path -> new path:
>
> | old (single repo) | new |
> |---|---|
> | `tipografia.py`, `tipografia.inx`, `presentacion/`, `data/`, `install.sh`, `packaging/`, `LICENSE`, `COPYING` | `src-inkscape-typography-plugin/` (same relative path) |
> | `README.md`, `docs/manual/` | `doc-inkscape-typography-plugin/` (same relative path) |
> | `tests/` | `test-inkscape-typography-plugin/tests/` |
>
> Tests now: `cmake -S test-inkscape-typography-plugin -B build && ctest --test-dir build` (the manual's chapter 5 and the
> text below keep the old command and paths, historical).

# Tipografía y estilos para Inkscape

Extensión de Inkscape para trabajar con **las fuentes que ya tienes instaladas**
sin listas fijas ni edición manual de XML/CSS.

La idea es que puedas:

- ver todas las familias tipográficas disponibles en tu sistema;
- buscar por nombre;
- crear tus propios grupos de fuentes («Mis serif», «Proyecto X», etc.);
- guardar estilos con fuente, tamaño, unidad, peso, cursiva, interlineado,
  espaciado y color;
- previsualizar el resultado antes de aplicarlo;
- aplicar un estilo al texto seleccionado;
- actualizar de una vez todos los textos que usan un estilo;
- importar fuentes propias en `.ttf`, `.otf` o `.ttc` desde la interfaz.

No hay una tipografía «oficial» del plugin. Los estilos iniciales usan
`serif`, `sans-serif` y `monospace` solo como ejemplo editable.

## Estado actual

Esta primera versión implementa el **gestor tipográfico**. Todavía no incluye
QR, iconos sociales, gráficas ni exportación de diapositivas; la arquitectura
está preparada para añadirlos después.

Probado con Inkscape **1.4.4** en Linux. La extensión usa GTK 3, Pango y
fontconfig, que Inkscape ya incluye en Windows/macOS/Linux.

## Instalación

### Instalación automática (Linux)

```bash
./install.sh
```

El script copia la extensión al perfil de Inkscape:

```text
~/.config/inkscape/extensions/presentaciones-tipografia/
```

Si usas un perfil alternativo, define `INKSCAPE_PROFILE_DIR` antes de ejecutar.
En una instalación Flatpak, la ruta suele ser
`~/.var/app/org.inkscape.Inkscape/config/inkscape/extensions/`; también puedes
pasar esa ruta con `INKSCAPE_PROFILE_DIR`.

### Instalación manual

Copia estas carpetas/archivos dentro de:

```text
~/.config/inkscape/extensions/presentaciones-tipografia/
```

- `tipografia.inx`
- `tipografia.py`
- `presentacion/`
- `data/`

En Windows suele ser:

```text
%APPDATA%\inkscape\extensions\presentaciones-tipografia\
```

En macOS, dentro del perfil de Inkscape:

```text
~/Library/Application Support/org.inkscape.Inkscape/config/inkscape/extensions/presentaciones-tipografia/
```

Reinicia Inkscape. La extensión aparecerá en:

```text
Extensiones > Presentaciones > Tipografía y estilos…
```

## Uso

1. Selecciona uno o varios objetos de texto en el lienzo.
2. Abre **Extensiones > Presentaciones > Tipografía y estilos…**.
3. En la pestaña **Fuentes**:
   - elige una familia de la lista (se obtiene del sistema);
   - escribe en «Buscar fuente» para filtrar;
   - crea grupos con **Nuevo grupo…**;
   - añade o quita fuentes de un grupo;
   - importa una fuente con **Importar fuente…**.
4. En la pestaña **Estilos**:
   - crea un estilo con **Nuevo**, o parte de uno existente con **Duplicar**;
   - elige fuente, tamaño, peso, cursiva, interlineado, espaciado y color;
   - revisa la vista previa;
   - **Guardar** guarda el estilo (y, si está marcada la casilla, actualiza
     los textos que ya lo usan);
   - **Actualizar textos** fuerza esa actualización;
   - **Aplicar a selección** aplica el estilo al texto seleccionado y cierra.

Los textos reciben una marca interna `data-tipografia`. Por eso un cambio de
estilo puede propagarse a todos los textos que lo usan sin que tengas que
seleccionarlos uno a uno.

Al aplicar un estilo se normalizan todos los tramos (`tspan`) del texto. Si
tenías una palabra suelta con otra fuente o peso, ese contraste local se
perderá; el estilo se aplica al objeto de texto completo.

## Importar una fuente propia

En la pestaña **Fuentes**, pulsa **Importar fuente…** y elige un archivo
`.ttf`, `.otf` o `.ttc`.

El plugin:

1. copia el archivo a la carpeta de fuentes del usuario;
2. ejecuta `fc-cache` si está disponible;
3. refresca la lista;
4. intenta seleccionar la familia importada.

Rutas de fuentes de usuario:

- Linux: `~/.local/share/fonts/` (o `$XDG_DATA_HOME/fonts`);
- macOS: `~/Library/Fonts/`;
- Windows: `%LOCALAPPDATA%\Microsoft\Windows\Fonts\`.

Si la fuente no aparece inmediatamente, reinicia Inkscape. Para que el PDF
exportado use la fuente, también debe estar instalada en el sistema: Inkscape
no usa de forma fiable las fuentes incrustadas en el SVG.

Formatos como `.woff` o `.woff2` no se importan actualmente; conviértelos a
`.otf` o `.ttf` antes de usarlos.

## Dónde se guardan los datos

La biblioteca tipográfica se guarda en el perfil de Inkscape:

```text
~/.config/inkscape/presentaciones/tipografia.json
```

En Windows/macOS se usa la carpeta de configuración equivalente del perfil de
Inkscape. El JSON es interno: no hace falta editarlo. Si quieres hacer una
copia de seguridad, copia ese archivo.

Las fuentes importadas no se guardan en esa carpeta: se copian a la carpeta de
fuentes del sistema/usuario.

## Pruebas

Desde la raíz del proyecto:

```bash
PYTHONPATH=/usr/share/inkscape/extensions:. \
  python3 -m unittest discover -s tests -v
```

También hay una prueba de apertura/cierre de la ventana:

```bash
PRESENTACIONES_CONFIG_DIR=/tmp/tipografia-test \
PYTHONPATH=/usr/share/inkscape/extensions:. \
python3 tipografia.py --smoke-test tests/fixtures/sample.svg > /tmp/out.svg
```

Aplicación no interactiva de un estilo por id (útil para pruebas):

```bash
PYTHONPATH=/usr/share/inkscape/extensions:. \
python3 tipografia.py --id=body --apply-style=sty_cuerpo \
  tests/fixtures/sample.svg > /tmp/out.svg
```

## Estructura

```text
tipografia.inx          Menú y metadatos de la extensión
tipografia.py           Entrada de Inkscape (EffectExtension)
presentacion/
  paths.py              Rutas de configuración y fuentes
  fonts.py              Descubrimiento e importación de fuentes
  store.py              Grupos, estilos y persistencia JSON
  apply.py              Aplicación/actualización sobre el SVG
  dialog.py             Interfaz GTK
data/defaults.json      Estilos de ejemplo
tests/                  Pruebas unitarias y SVG de ejemplo
install.sh              Instalador para Linux
```

## Limitaciones y siguientes pasos

- La importación de fuentes en Windows es «best effort»; puede requerir
  reiniciar Inkscape o instalar la fuente desde el sistema.
- Todavía no hay interfaz para desinstalar una fuente importada; se puede
  borrar el archivo de la carpeta de fuentes.
- Los estilos son planos; se pueden añadir carpetas/grupos de estilos más
  adelante.
- La vista previa es una aproximación de Pango; el resultado final puede
  variar ligeramente según la versión de Inkscape y la fuente.
- Próximos módulos: QR, iconos, gráficas y exportación PNG/PDF.

## Documentación y paquete

- Manual (APA, LaTeX, en inglés): `docs/manual/` (se compila con `latexmk`).
- Paquete de Arch: `packaging/arch/PKGBUILD` (`makepkg -f`); instala la
  extensión en `/usr/share/inkscape/extensions/`.
- `tests/test_apply.py` busca `inkex` en las carpetas habituales de Inkscape;
  si no lo encuentra, se omite con un aviso.

## Licencia

GPL-3.0-or-later. Es compatible con la licencia GPL-2.0-or-later de Inkscape.
