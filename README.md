# Store Check Paraguay Trading

Web para relevar puntos de venta desde el celular: búsqueda de cliente con código, supervisor, coordinador y canal; ubicación GPS; mix por canal; góndola primaria; exhibiciones adicionales; fotos. Exporta PDF y PowerPoint con el formato de la plantilla de Store Check.

- `index.html`: la app completa (sin servidor).
- `data/datos.enc`: maestro de clientes y mix de artículos **cifrados** (AES-GCM). La app pide la clave de acceso la primera vez.
- Los relevamientos y las fotos se guardan solo en el navegador de cada dispositivo.

Para actualizar los datos hay que volver a generar `data/datos.enc` a partir del maestro de clientes y el archivo de artículos.
