# Dashboard de valorización CSII

Dashboard web con visor 3D del modelo 100003-CNSY001-000-XX-MD-EE-000113.
Muestra el estado de cada partida por alcance:

- **Valorizado**: `CSII_PROTOCOLO` contiene **INT** y `CSII_LINK_CALIDAD` tiene valor.
- **En proceso**: tiene protocolo o link, pero no ambos.
- **Pendiente**: sin protocolo ni link.

## Archivos del repositorio

| Archivo | Qué es | Cuándo cambia |
|---|---|---|
| `index.html` | El dashboard (página web) | Cuando se mejora el dashboard |
| `datos.json` | Parámetros CSII de cada elemento leídos de Revit (alcance, partida, protocolo, link, fechas) | Cada vez que se actualizan datos en Revit |
| `modelo.bin.gz` | Geometría 3D del modelo, comprimida desde el IFC | Solo si cambia la geometría (nuevos elementos) |
| `.nojekyll` | Archivo vacío que pide a GitHub Pages publicar todo tal cual | Nunca |
| `README.md` | Esta guía | — |

## Lo que se necesita

1. Una cuenta de GitHub (https://github.com/signup).
2. Los 5 archivos de la carpeta `visor-github`.
3. Un navegador. No hace falta instalar Git ni ningún programa.

## Publicar por primera vez

1. En GitHub pulsa **+ → New repository**.
   - Nombre: `visor-valorizados` (o el que prefieras).
   - Visibilidad: **Public** (GitHub Pages gratis solo publica repositorios públicos).
   - Pulsa **Create repository**.
2. En la página del repositorio pulsa **uploading an existing file** (o **Add file → Upload files**).
3. Abre la carpeta `visor-github`, selecciona los archivos **por dentro** (Ctrl + A) y arrástralos. No arrastres la carpeta.
   - `modelo.bin.gz` puede verse en Windows como "modelo.bin / Carpeta comprimida": **no lo descomprimas**, súbelo tal cual.
   - Si `.nojekyll` no se deja arrastrar, no pasa nada.
4. Pulsa **Commit changes** y espera a que termine la subida.
5. Ve a **Settings → Pages**. En **Build and deployment → Source** elige **Deploy from a branch**, rama **main**, carpeta **/ (root)** y pulsa **Save**.
6. Espera 1 a 2 minutos y recarga esa página: arriba aparecerá el link, por ejemplo
   `https://TU-USUARIO.github.io/visor-valorizados/`

## Actualizar el dashboard cuando cambian los datos en Revit

1. Con el modelo abierto en Revit, se vuelve a generar `datos.json` (lo hace Claude con Horizun en unos minutos; es solo lectura, no modifica el modelo).
2. En el repositorio: **Add file → Upload files**, arrastra el `datos.json` nuevo y pulsa **Commit changes** (reemplaza al anterior).
3. Espera 1 a 2 minutos y abre el link con **Ctrl + F5** para que el navegador no use la versión guardada.

Si se agregaron elementos nuevos al modelo, además hay que exportar un IFC nuevo desde Revit para regenerar `modelo.bin.gz`.

## Uso del dashboard

- **Alcance** y **Partida** (desplegables) filtran indicadores, tabla y 3D.
- Clic en una barra de "Avance por alcance" o en una fila de la tabla también filtra.
- En el 3D: botones de estado para mostrar u ocultar, "Color por" estado o alcance, "Encuadrar selección" y búsqueda por ElementId.
- Clic en un elemento del 3D muestra su ficha y el botón "Abrir en ACC" del link de calidad.
- "Descargar tabla (CSV)" exporta la tabla de partidas con el filtro actual.

## Avisos

- El repositorio es público: quien tenga el link ve el modelo, las partidas y los links de ACC (abrir esos links sí requiere sesión en ACC).
- La página no funciona con doble clic en el archivo (`file://`); se abre desde el link de GitHub Pages.
- Los datos son una foto de la fecha que indica la cabecera del dashboard.
