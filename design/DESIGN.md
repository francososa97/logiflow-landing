# LogiFlow: sistema de diseño

Una sola marca para la landing y el sistema. Los valores están en `tokens.css`; el aspecto exacto, en `pantallas/*.html`. Si este texto y un HTML difieren, manda el HTML.

## Reglas

1. **Un acento.** Verde `--lf-green` solo para la acción primaria y la selección. Una acción primaria por zona. Se eliminan el índigo, el azul de botones y los degradados.
2. **El color de estado no se usa para decorar.** Entregado, en camino, pendiente, fallido y alerta tienen color + ícono + texto. Nunca solo color.
3. **Sin emojis en la interfaz.** Íconos de línea (lucide), trazo 1.8, 18 a 20 px.
4. **Space Grotesk** para títulos, botones y números grandes. **Manrope** para todo lo demás. **JetBrains Mono** solo para códigos de envío.
5. **Sin mayúsculas sostenidas** ni etiquetas arriba de los títulos.
6. **Sin sombras.** La jerarquía sale del fondo y de bordes de 1 px.
7. **No mostrar tendencias sin dato real.** Si no hay período anterior para comparar, no se muestra porcentaje.
8. Textos en español rioplatense, en minúscula tipo oración ("Nuevo envío", no "Nuevo Envío").

## Tipografía

| Uso | Fuente | Tamaño / interlínea | Tracking |
|---|---|---|---|
| H1 landing | Space Grotesk 600 | clamp(38px, 4.7vw, 64px) / 1.03 | -0.035em |
| H2 landing | Space Grotesk 600 | clamp(30px, 3.4vw, 44px) / 1.1 | -0.025em |
| H1 sistema | Space Grotesk 600 | 30px / 1.15 | -0.02em |
| Título de tarjeta | Space Grotesk 600 | 19px | 0 |
| Texto landing | Manrope 400 | 16 a 19px / 1.55 | 0 |
| Texto sistema | Manrope 400 a 700 | 15px / 1.55 | 0 |
| Secundario | Manrope 400 | 14px | 0 |
| Código | JetBrains Mono 500 | 14px | 0 |

Mínimo: 13px, solo en chips y grupos del menú. Números en tablas con `tabular-nums`.

## Componentes

- **Botón**: alto 44 (52 en landing), radio 10, padding 16 (24). Variantes: `primary`, `secondary`, `ink` (sobre fondo oscuro), `danger`. Guardando: deshabilitado, con texto "Guardando…".
- **Chip de estado**: alto 26, radio 6, ícono 13, texto 13/700.
- **Campo**: label visible arriba, alto 44, ayuda debajo. Error: borde 2px `#B3401A` y mensaje que dice cómo corregirlo.
- **Tarjeta**: `--lf-surface`, borde `--lf-line`, radio 12. No anidar tarjetas.
- **Tabla**: encabezado 14/600 en `--lf-muted`, celda 14px 16px, línea inferior por celda, sin líneas verticales.
- **Foco**: outline 3px `--lf-green`, offset 2px, en todo control.
- **Vacío, error y carga**: los tres son obligatorios en cada lista. Ver `Componentes.html`.

## Pantallas

### Landing (`Main.html`)
Orden: encabezado, hero con mapa de ruta, comparación Hoy / Con LogiFlow, cuatro pasos, chofer y cliente, para quién es, precios, preguntas, cierre.
El mapa y los teléfonos son SVG y HTML, no capturas.

### Panel del día (`Panel.html`)
Responde en orden: cómo viene el día, qué tengo que resolver, cómo va cada ruta.
- Avance: una barra apilada con los cuatro estados. Reemplaza las cinco tarjetas y la dona.
- "Cosas para resolver": cada alerta trae su acción. Si no hay alertas, el bloque no se muestra.
- Rutas de hoy: tocar una fila abre la ruta.
- Mapa en vivo: el mapa real de Leaflet, con las rutas y etiquetas de este estilo.
- Tasa de entrega = entregados / (entregados + fallidos). Sin intentos, mostrar "Sin entregas todavía".

### Envíos (`Envios.html`)
- Pestañas por estado con cantidad. Filtros y pestaña quedan en la URL.
- Al marcar envíos aparece la barra oscura de acciones; sin selección, no está.
- Tocar una fila abre el detalle a la derecha sin perder la lista. Escape lo cierra.

## Responsive

- **1200 o más**: como en las pantallas.
- **768 a 1199**: menú colapsado a íconos con tooltip; el detalle del envío se abre como panel sobre la lista.
- **Menos de 768**: menú en un cajón que se abre desde un botón en el encabezado (los HTML lo apilan arriba: no copiar eso). Tablas como lista: destinatario y dirección, chip de estado, chofer. Pestañas en una fila con scroll horizontal. Detalle a pantalla completa. Los números del avance, en 2 columnas.
- Landing en menos de 640: comparación apilada por fila, primero "Hoy" y debajo "Con LogiFlow". Navegación reducida a logo y "Pedir demo".

## Datos

Nombres, direcciones, clientes y cantidades de las pantallas son de ejemplo. No van al código: se conectan los datos reales.
