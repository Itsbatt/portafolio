BIO-LINK — GUÍA RÁPIDA
=====================

Catálogo de canciones: canciones.json
-------------------------------------
Cada canción solo necesita el campo src:

    {
      "src": "assets/songs/01 - SOLO POR VOS.mp3"
    }

- src ... Ruta del audio (.mp3, .wav u .ogg).

Opcional, solo para sobrescribir lo que viene del archivo:

    "title": "Nombre manual"
    "cover": "assets/songs/portada.jpg"

Metadatos y portada automáticos
-------------------------------
La web lee la etiqueta ID3 del propio .mp3 al vuelo:
- Título (TIT2) y artista (TPE1).
- Carátula incrustada (APIC): se usa como miniatura del dock, en la
  lista de canciones y para extraer la paleta de colores de la web
  (acento neón, halo, degradados, botón de play y barra de progreso).

Si el .mp3 no trae carátula, se usan los morados por defecto. Si se
abre con file:// y el navegador bloquea la lectura de bytes, también.

Las portadas se leen una sola vez y quedan en memoria (jsmediatags
descarga el .mp3 completo al elegir la canción).

Para cambiar de canción usa el botón "Siguiente" del reproductor (o
activa el aleatorio, que además recuerda el orden).

Reproducción aleatoria con memoria
----------------------------------
El botón de aleatorio (primer icono del reproductor) baraja las 27
canciones sin repetir ninguna hasta completar la vuelta. La web guarda
en el navegador (localStorage, clave "bio-link:player"):
- si el aleatorio está activado,
- el orden barajado y la posición,
- la última canción reproducida.

Al recargar la página se mantiene ese estado y suena la misma canción
(sin autoplay). Al terminar una canción pasa a la siguiente (aleatoria
o en orden, según el botón).

Archivos en assets/
-------------------
1) assets/avatar.png ......... Foto de perfil (circular).
2) assets/songs/*.mp3 ........ Las canciones reales (27).

Sustituye un .mp3 manteniendo el nombre y la ruta, o cambia la ruta en
canciones.json. Si falta el audio, suena el pad sintetizado para que
Play siempre funcione.

Nick, bio y usuario de Discord
------------------------------
En index.html, al principio del <script>, dentro de CONFIG:

    nick: '.bat',
    bio: 'so crazy men',
    discordUser: '.bat_.'

Redes sociales
--------------
En el HTML, dentro de <nav class="socials">, edita los href de GitHub,
Instagram y Steam. Discord copia al portapapeles el usuario de CONFIG.

Notas
-----
- La web carga canciones.json; si abres el archivo con file:// y el
  navegador bloquea fetch, se usa la lista de respaldo del script
  (los mismos 27 .mp3).
- La barra del reproductor permite clic y arrastre para buscar.
