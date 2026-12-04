<div align="center">

# LuminaGlass

### Estudio fotográfico con interfaz Liquid Glass

[![HTML](https://img.shields.io/badge/HTML-100%25-E34F26?logo=html5&logoColor=white)](LuminaGlass.html)
[![Licencia](https://img.shields.io/badge/Licencia-Apache_2.0-blue.svg)](LICENSE)
[![Estado](https://img.shields.io/badge/Estado-Activo-success.svg)](#)

**LuminaGlass** es un editor de fotografías ligero que procesa las imágenes directamente en el navegador. Sin servidores, sin API externa y sin subir tus fotos a la nube.

</div>

## Vista previa

Abre [`LuminaGlass.html`](LuminaGlass.html) en tu navegador para iniciar el estudio. Puedes cargar una imagen, compararla con la versión original y descargar el resultado.

> El procesamiento se realiza localmente mediante Canvas y JavaScript.

## Características

- Mejora automática adaptable a iluminación, rango dinámico y nitidez
- Comparación interactiva antes/después con divisor desplazable
- Ajustes manuales de brillo, contraste, nitidez, saturación y calidez
- Subida por selección de archivo, arrastrar y soltar o pegar desde el portapapeles
- Vista previa con zoom y desplazamiento
- Exportación en JPG, PNG y WebP
- Recortes originales, cuadrados 1:1, retrato 4:5 y panorámicos 16:9
- Escala de exportación configurable entre 1% y 400%
- Compartir mediante Web Share API cuando el navegador lo permite
- Interfaz responsive con efecto Liquid Glass y modo de transparencia reducida

## Formatos admitidos

- JPG / JPEG
- PNG
- WebP
- AVIF
- GIF y otros formatos compatibles con el navegador

## Uso rápido

1. Descarga o clona el repositorio:

```bash
git clone https://github.com/programador777lolxddd-dot/LuminaGlass.git
cd LuminaGlass
```

2. Abre `LuminaGlass.html` directamente en tu navegador.

3. También puedes iniciar un servidor local:

```bash
python -m http.server 8000
```

4. Visita `http://localhost:8000/LuminaGlass.html`.

5. Sube una fotografía con **Seleccionar fotografía**, arrastrándola a la pantalla o usando `Ctrl+V` / `⌘V`.

## Flujo de edición

1. **Mejorar con IA:** calcula automáticamente una receta de ajuste basada en la imagen.
2. **Ajuste fino:** modifica los parámetros manualmente si necesitas personalizar el resultado.
3. **Comparación:** mueve la línea central o activa la vista original para comprobar el cambio.
4. **Exportar:** elige formato, tamaño y proporción antes de descargar o compartir.

## Controles útiles

| Acción | Control |
|---|---|
| Subir fotografía | Botón **Subir foto** |
| Ver original | Mantén pulsado **Mantener para ver original** |
| Vista original mediante teclado | Mantén presionada la barra espaciadora |
| Alternar comparación | **Divisor activo** / **Solo mejorada** |
| Zoom | Controles `+` y `−` o rueda del ratón |
| Mostrar ajustes | **Ajuste fino** |

## Tecnologías

- HTML5
- CSS moderno
- JavaScript nativo
- Canvas 2D API
- Tailwind CSS mediante CDN
- Lucide Icons mediante CDN
- Google Fonts

No requiere instalación de dependencias ni compilación.

## Privacidad

Las imágenes se leen y procesan dentro del navegador. LuminaGlass no incorpora bases de datos, seguimiento ni servicios de carga. Los recursos de terceros —Tailwind CSS, Lucide Icons y Google Fonts— pueden solicitarse desde sus respectivos CDN.

## Compatibilidad

LuminaGlass funciona mejor en navegadores actuales compatibles con:

- Canvas 2D
- `backdrop-filter`
- `Clipboard API`
- `Web Share API` y compartir archivos
- `URL.createObjectURL`

La función de compartir nativo depende de la compatibilidad del sistema y el navegador.

## Licencia

Este proyecto está publicado bajo la licencia **Apache License 2.0**. Consulta el archivo [`LICENSE`](LICENSE) para conocer los términos completos.

## Autor

Desarrollado por [programador777lolxddd-dot](https://github.com/programador777lolxddd-dot).
