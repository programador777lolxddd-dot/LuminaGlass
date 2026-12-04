<div align="center">

<div align="center">

  <img src="https://github.com/user-attachments/assets/597198a3-8ecd-4b2a-9a29-bef3504f78e3" width="120" alt="LuminaGlass">

  # LuminaGlass


### Estudio fotográfico con interfaz Liquid Glass

[![Abrir LuminaGlass](https://img.shields.io/badge/🌐_Abrir-LuminaGlass-38bdf8?style=for-the-badge)](LuminaGlass.html)
[![HTML](https://img.shields.io/badge/HTML-100%25-E34F26?style=for-the-badge&logo=html5&logoColor=white)](LuminaGlass.html)
[![Licencia](https://img.shields.io/badge/Licencia-Apache_2.0-blue?style=for-the-badge)](LICENSE)

**LuminaGlass** convierte una fotografía directamente en el navegador: ilumina sombras, controla el color y el contraste, ofrece una comparación antes/después y permite exportar el resultado sin subir la imagen a ningún servidor.

</div>

## Vista previa

Abre [`LuminaGlass.html`](LuminaGlass.html) para iniciar la aplicación. Puedes seleccionar una imagen desde el dispositivo, arrastrarla a la ventana o pegarla desde el portapapeles.

## Características

- Mejora automática adaptable a iluminación, rango dinámico y nitidez
- Modo UltrA HD para un ajuste más intenso
- Comparación interactiva antes/después con divisor desplazable
- Vista previa de la imagen original al mantener pulsada la barra espaciadora
- Controles manuales de brillo, contraste, nitidez, saturación y calidez
- Zoom configurable con desplazamiento y panorámica
- Arrastrar y soltar, selección de archivo y pegado desde el portapapeles
- Exportación en JPEG, PNG y WebP
- Recortes originales, 1:1, 4:5 y panorámico 16:9
- Escala de exportación configurable entre 1% y 400%
- Uso compartido mediante la Web Share API cuando está disponible
- Interfaz responsive con efecto Liquid Glass y soporte para modo de transparencia reducida

## Uso rápido

### Ejecutar directamente

1. Descarga o clona el repositorio:

```bash
git clone https://github.com/programador777lolxddd-dot/LuminaGlass.git
cd LuminaGlass
```

2. Abre `LuminaGlass.html` en tu navegador.

### Ejecutar con un servidor local

```bash
python -m http.server 8000
```

Después visita:

```text
http://localhost:8000/LuminaGlass.html
```

## Flujo de edición

1. **Subir:** selecciona o arrastra una imagen compatible.
2. **Mejorar:** pulsa **Mejorar con IA** para generar una receta automática.
3. **Ajustar:** usa los controles manuales para afinar el resultado.
4. **Comparar:** mueve el divisor central o mantén pulsado el botón de vista original.
5. **Exportar:** elige formato, tamaño, escala y proporción.
6. **Guardar o compartir:** descarga la fotografía o usa las opciones nativas del navegador.

## Controles

| Acción | Control |
|---|---|
| Subir una fotografía | **Subir foto** |
| Mejorar automáticamente | **Mejorar con IA** |
| Restaurar ajustes | **Original** |
| Ver temporalmente la imagen original | Mantener pulsada la barra espaciadora |
| Comparar ambas versiones | Divisor desplazable |
| Alternar el modo comparación | **Divisor activo** / **Solo mejorada** |
| Zoom | Controles `+` y `−` o rueda del ratón |
| Ajustes manuales | **Ajuste fino** |

## Formatos admitidos

- JPEG / JPG
- PNG
- WebP
- AVIF
- GIF y otros formatos compatibles con el navegador

La compatibilidad con AVIF, GIF y determinados formatos puede variar según el navegador utilizado.

## Tecnologías

- HTML5
- CSS moderno
- JavaScript sin frameworks
- Canvas 2D API
- Tailwind CSS mediante CDN
- Lucide Icons mediante CDN
- Google Fonts

No requiere dependencias locales, compiladores ni gestores de paquetes.

## Privacidad

Las imágenes se leen y procesan dentro del navegador mediante Canvas. LuminaGlass no utiliza una base de datos, no almacena fotografías ni realiza seguimiento propio.

Tailwind CSS, Lucide Icons y Google Fonts pueden solicitar sus recursos desde CDN externos. La imagen que editas no se transmite a esos servicios.

## Compatibilidad

LuminaGlass funciona mejor en navegadores actuales compatibles con:

- Canvas 2D
- `backdrop-filter`
- Clipboard API
- Web Share API
- `URL.createObjectURL`

Las funciones que dependan de APIs externas pueden variar según el sistema operativo y el navegador.

## Licencia

Este proyecto se distribuye bajo la [Licencia Apache 2.0](LICENSE).

## Autor

Desarrollado por [@programador777lolxddd-dot](https://github.com/programador777lolxddd-dot).
