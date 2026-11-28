# Videos del equipo

Cada integrante sube aquí su video con el nombre que le toca. La presentación lo muestra automáticamente en la slide de videos.

| Integrante | Nombre del archivo |
|---|---|
| Héctor | `integrante1.mp4` |
| [Integrante 2] | `integrante2.mp4` |
| [Integrante 3] | `integrante3.mp4` |
| [Integrante 4] | `integrante4.mp4` |

## Requisitos del video

- **Formato:** MP4 (H.264). Es el que reproducen todos los navegadores. Evita .MOV o .MKV.
- **Duración:** 1–2 minutos.
- **Resolución:** 720p es suficiente.
- **Peso:** menos de **25 MB**, que es el límite para subir desde la página de GitHub. GitHub rechaza cualquier archivo de más de 100 MB.
- **Contenido:** reflexiones finales y lecciones aprendidas del proyecto.

## Cómo comprimir el video

**Opción A: HandBrake (con interfaz gráfica, gratis)**
1. Descarga HandBrake desde https://handbrake.fr
2. Abre tu video y elige el preset **Fast 720p30**.
3. Exporta como `.mp4`.

**Opción B: ffmpeg (línea de comandos)**
```bash
ffmpeg -i mi_video_original.mov -vf "scale=-2:720" -c:v libx264 -preset veryfast -crf 28 \
       -c:a aac -b:a 96k -movflags +faststart integranteN.mp4
```
Si sigue pesando más de 25 MB, sube el `-crf` a 30 o 32.

## Cómo subirlo

1. En GitHub, entra a la carpeta `videos/`.
2. **Add file → Upload files** y arrastra tu `integranteN.mp4`.
3. Escribe un mensaje, por ejemplo `Video de Héctor`, y da clic en **Commit changes**.
4. Espera 1–2 minutos y recarga la presentación.
