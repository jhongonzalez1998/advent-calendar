# Calendario de Adviento ❤️

Página web estática de un calendario de Adviento romántico de 24 días.

## Tecnologías
- HTML
- CSS
- JavaScript (sin frameworks ni dependencias de instalación)

## Probar localmente
Abre `index.html` en un navegador.

## Personalizar
1. Edita el título y el texto de bienvenida dentro de `index.html`.
2. Edita el arreglo `surprises` al final del archivo para cambiar títulos y mensajes.
3. Para añadir fotografías, crea una carpeta `images/`, sube allí tus fotos y asigna una ruta, por ejemplo:
   `image: "images/recuerdo-1.jpg"`
4. Para añadir un enlace a una canción o video, asigna una URL en la propiedad `link` del día correspondiente.

## Publicar en Vercel
1. Crea un repositorio en GitHub y sube `index.html` y `README.md`.
2. Entra a Vercel e inicia sesión con GitHub.
3. Importa el repositorio.
4. Para este proyecto estático, no necesitas Build Command ni Output Directory especial; puedes dejar los valores predeterminados o usar `.` como directorio de salida.
5. Pulsa Deploy.

## Desbloqueo de días
El calendario está configurado para diciembre de 2026. Cada casilla se habilita en su fecha. Los días abiertos se guardan en el navegador mediante `localStorage`, por lo que el progreso se conserva en el mismo navegador/dispositivo.

## Privacidad
Un repositorio privado no hace privada la web desplegada. Cualquier persona que tenga el enlace público de Vercel puede abrirla. No incluyas datos sensibles ni enlaces que deban permanecer confidenciales.
