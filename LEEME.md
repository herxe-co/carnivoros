# Carnívoros Restaurante Grill — página web

Sitio estático: `index.html`, `privacidad.html` y la carpeta `assets/`. Funciona en GitHub Pages sin configuración extra.

## Antes de publicar
- [x] Número del restaurante confirmado por Jairo: 304 597 3860 (`const WA` en `index.html`, el teléfono de Domicilios, el pie y `privacidad.html`).
- [ ] Completar en `privacidad.html`: nombre o razón social, cédula o NIT, y correo electrónico (buscar los textos entre corchetes).
- [ ] Revisar que los precios de la carta sigan vigentes.

## Cambios frecuentes
- **Carta:** objeto `M` en el script de `index.html`. Cada plato es `['Nombre', precio, 'descripción']`.
- **Horario:** función `estado()` del script y bloque "Horario" de la sección Visítanos.
- **Fotos:** reemplazar los archivos de `assets/` con el mismo nombre.
- **Foto de portada:** hay tres tamaños (`salon-640`, `salon-1024`, `salon-1600`); cada celular descarga solo el que le sirve. Si cambia la foto, hay que generar los tres. El logo también va en dos tamaños (`logo-120` para el encabezado y el pie, `logo-400` para la portada).

## Pendiente con el cliente
- Puntos móviles (Punto de las patillas y Punto del mercado): dirección, horario y si siguen activos.
- Fotos de platos y foto original de Jairo y su esposa.
- Dominio propio.

Diseño y desarrollo: HERXE · Iván Vergara

## Ilustraciones de categorías
Están en `assets/categorias/` (una SVG por categoría, estilo medallón del logo, hechas para esta página). Para cambiar una, reemplaza el archivo con el mismo nombre. Si una categoría no tiene archivo, se quita de `ILUS` en `index.html` y se muestra solo con texto.
