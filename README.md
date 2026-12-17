# Imágenes de los mapas de The Towers

Renders de cada mapa para el anuncio de host en Discord. El addon arma la URL
`https://raw.githubusercontent.com/CendraTeam/tt-map-img/main/<slug>.png`, con el slug de las piezas del mapa
(`ttmap:classic_x0` → `classic.png`).

Se generan con `tools/maps/render_maps.py` del repo del addon (ver `tools/maps/LEEME.md`). Cuando cambia un mapa o
se suma uno, se vuelve a generar su render y se sube acá con el mismo nombre.

El repo tiene que ser público: Discord baja las imágenes sin iniciar sesión.
