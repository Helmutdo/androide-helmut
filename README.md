# Helmut Schweitzer - Landing Page Standalone

Esta es la versión **HTML básico (sin NPM ni Node.js)** de la Landing Page que solicitaste.

## Características

1. **Eficiencia Extrema**: Usamos HTML puro, JavaScript sin bundlers y Tailwind CSS desde CDN para mantener el código brutalmente simple.
2. **Hero 3D (Animación al Scroll)**: Toda la magia del efecto *"eye -> planet"* está programada en Javascript nativo interactuando con un elemento `<canvas>`.
3. **Cero Dependencias PESADAS**: Las imágenes que cargan en el Hero están en la carpeta `frames/` optimizadas en formato `WebP` (aprox. 4 MB en total, distribuidas en 80 imágenes para máxima fluidez a 100% FPS). Los íconos se cargan vía CDN (< 1MB).
4. **WhatsApp Deep Links**: Los enlaces del área de "Services" y los botones de contacto contienen los enlaces que abren la aplicación de WhatsApp con un mensaje predeterminado. El número de teléfono destino está configurado globalmente en `index.html`.

## Cómo Modificar el Sitio

Abre el archivo `index.html` con cualquier editor de texto o IDE.

### Cambiar el número de celular asociado

Ve hacia la parte final del archivo. Busca la siguiente etiqueta `<script>` y modifica la variable:
```javascript
const waNumber = '1234567890'; // <-- Pon tu número en formato internacional, ej '52155000000'
```

### Cambiar el texto de los servicios o proyectos

En la parte inferior de `index.html`, en el código Javascript, verás arreglos como `services` o `projects` donde puedes actualizar rápidamente todo el catálogo:
```javascript
const services = [
  ...
  { id: 'web', icon: 'globe', title: "Desarrollo Web", desc: "..." },
]
```

### Animación 

Las fotos extraídas de tu MP4 original están numeradas del `frame_001.webp` al `frame_080.webp` en la carpeta `frames/`. Si alguna vez decides cambiar de animación, tan solo exporta imágenes con el mismo esquema de nombres a esa carpeta.

## Cómo Ver o Alojar este sitio (Host)

Dado que no usa NPM, no necesitas compilar nada.
1. Haz doble clic en el archivo `index.html` en tu navegador, y funcionará de inmediato.
2. Sube esta carpeta directamente a un servicio de *hosting* estático como GitHub Pages, Netlify Drop, Vercel, o un Servidor Apache tradicional (usando cPanel/FTP).
