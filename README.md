# Visor de elementos valorizados CSII

Visor 3D web del modelo 100003-CNSY001-000-XX-MD-EE-000113.
Muestra en **rojo** los elementos valorizados: `CSII_PROTOCOLO` contiene **INT** y `CSII_LINK_CALIDAD` tiene valor.

- `index.html`: el visor (three.js desde jsDelivr).
- `modelo.bin.gz`: el modelo IFC precompilado (4,2 MB) con el estado de valorizado incorporado.
- `.nojekyll`: indica a GitHub Pages que publique los archivos tal cual.

Datos tomados de Revit el 22/11/2026. Cuando cambien los protocolos o links, hay que regenerar `modelo.bin.gz` y volver a subirlo.

## Publicar en GitHub Pages (sin instalar nada)

1. Entra a https://github.com y crea un repositorio nuevo, por ejemplo `visor-valorizados`, de tipo **Public**.
2. En el repositorio: **Add file → Upload files**. Arrastra los archivos `index.html`, `modelo.bin.gz`, `README.md` y `.nojekyll`, y pulsa **Commit changes**.
   - Si el navegador no deja arrastrar `.nojekyll` por ser un archivo oculto, no pasa nada: el visor funciona igual.
3. Ve a **Settings → Pages**. En **Source** elige **Deploy from a branch**, rama `main`, carpeta `/ (root)` y pulsa **Save**.
4. En uno o dos minutos el visor queda en:

   `https://TU-USUARIO.github.io/visor-valorizados/`

## Uso

- Arrastra para girar, rueda para zoom, clic derecho para desplazar.
- Clic sobre un elemento para ver su ElementId, nombre, tipo IFC y estado.
- "Buscar por ElementId" encuadra y resalta un elemento de Revit.
- El archivo no se abre con doble clic (el navegador bloquea la carga del modelo en `file://`); se abre desde GitHub Pages o cualquier servidor web.
