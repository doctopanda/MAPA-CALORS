# MAPA-CALORS

Visor territorial de CALORS OMNIS · Sonora. 72 municipios, seis distritos, capa base OpenStreetMap y modo vectorial. No incluye microdatos ni agregados epidemiológicos publicados.

## Publicación
En Settings → Pages selecciona Deploy from a branch → main → / (root) → Save. La URL prevista es https://doctopanda.github.io/MAPA-CALORS/ una vez que Pages finalice el despliegue.

## Datos locales
El modo Datos agregados locales acepta CSV con exactamente dos columnas: `codigo,valor`. Usa clave municipal de cinco dígitos, valor no negativo y una fila por municipio. Puede generarse desde CALORS OMNIS con Exportar capa agregada CSV. Los valores permanecen en memoria de la sesión; no se escriben al repositorio ni se cargan datos epidemiológicos por red. Retira los datos al cerrar la sesión. No importes datos individuales.

## Cartografía
Geometría del catálogo Sonora 2026 proporcionado en AURA, división operativa integrada en CALORS. Leaflet 1.9.4 con SRI; teselas de OpenStreetMap con atribución visible, sin descarga masiva o precarga. Solo se solicitan teselas de la vista consultada cuando la capa está activa. El mapa base puede apagarse.
