# Sitio de la agencia — landing + cotizador

Dos páginas estáticas, sin dependencias ni build. Se pueden abrir directo en el navegador o subir a cualquier hosting.

- **`index.html`** — landing enfocada en dueños de negocio: catálogo con micro-animaciones, sección multi-marca, proceso y reglas claras. Todos los caminos llevan al cotizador.
- **`cotizador.html`** — herramienta de propuestas en 3 pasos:
  1. **Marcas**: el cliente carga sus negocios y (opcional) marca objetivos → el sistema le sugiere servicios.
  2. **Servicios**: catálogo con demos animadas, toggles, chips, checkboxes y sliders. Total en vivo en la barra inferior.
  3. **Propuesta**: mapa de nodos del sistema elegido, desglose por marca, total en USD/ARS con esquema 50/50, envío por WhatsApp o mail e impresión a PDF.

## Qué editar antes de publicar

Todo está al inicio del `<script>` de `cotizador.html`:

| Qué | Dónde |
|---|---|
| Precios de cada servicio | objeto `CATALOGO` (valores en USD) |
| Planes de soporte mensual | array `SOPORTE` |
| Tasa de cambio ARS | `CFG.tasaARS` |
| WhatsApp de contacto | `CFG.whatsapp` (ej: `'5491122334455'`; si queda vacío usa el mail) |
| Mail de contacto | `CFG.email` |
| Nombre de la agencia | `CFG.agencia` + reemplazar `[Nombre de la agencia]` y las cajas `LOGO` en ambos HTML |

La selección del cliente se guarda en `localStorage`, así que puede volver más tarde sin perder su propuesta.
