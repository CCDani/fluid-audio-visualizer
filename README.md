# fluid-audio-visualizer

Fluid Audio Visualizer 🎵
Esta es una adaptación web de la popular simulación de fluidos en WebGL, diseñada originalmente como un fondo de pantalla para Lively Wallpaper.

Este proyecto toma los archivos fuente originales y los modifica para que se ejecuten de forma independiente en cualquier navegador web moderno, reaccionando al audio del micrófono en lugar del audio del sistema.

🚀 Cambios y Características
Adaptación Web: Se ha modificado el script.js para que funcione sin depender de la aplicación Lively Wallpaper.

Visualizador de Micrófono: Se ha reemplazado la función livelyAudioListener (que escuchaba el audio del sistema) por la Web Audio API (navigator.mediaDevices.getUserMedia) para reaccionar al audio de entrada del micrófono.

Panel de Opciones: Se ha implementado un panel de control usando dat.GUI que recrea todas las opciones de personalización (calidad, vorticidad, bloom, etc.) que se encontraban en el archivo LivelyProperties.json original.

Ajuste de Audio: La lógica de audio en la función update ha sido ajustada para enfocarse en rangos de frecuencia específicos (graves) e incluye un umbral de sensibilidad para ignorar el ruido de fondo.

📄 Archivos Originales
Los archivos base (index.html, script.js)
