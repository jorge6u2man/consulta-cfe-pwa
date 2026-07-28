# Consulta CFE — Almacenes Ideal

Aplicación local para consultar recibos CFE, armar la lista de cobro y calcular el cambio.

## Uso diario

1. Abre **Consulta CFE**.
2. En **Cargar o cambiar base CSV**, selecciona la base actual.
3. Consulta por número de servicio o por localidad.
4. Agrega cada recibo al cobro, registra el efectivo y revisa el cambio.
5. Presiona **Nuevo cobro** al terminar la atención.

La base se mantiene solamente mientras la aplicación está abierta y no se envía a ningún servidor.

## Instalar como aplicación

Para que aparezca el ícono y funcione sin internet después de la primera carga, esta carpeta debe publicarse en una dirección **HTTPS** (un sitio seguro). No requiere Play Store ni instalar un APK.

- **Android (Chrome):** abre `index.html` desde la dirección HTTPS y usa el menú ⋮ → **Instalar aplicación** o **Agregar a pantalla principal**.
- **Windows (Chrome o Edge):** abre la dirección HTTPS y selecciona el ícono de instalación de la barra de direcciones.
- **macOS:** Chrome permite instalarla desde la barra de direcciones; Safari puede añadirla al Dock desde el menú **Archivo**.

Tras instalarla y abrirla una vez con conexión, la interfaz queda en el equipo para abrirse aun sin internet. El archivo CSV seguirá cargándose manualmente desde el teléfono o computadora.

## Archivos de la aplicación

- `index.html`: interfaz y lógica de consulta.
- `manifest.webmanifest`: nombre, icono y comportamiento instalable.
- `service-worker.js`: conserva la aplicación disponible sin conexión.
- `icon.svg`: icono de la aplicación.
