# WEB-CHUFRU-CLAUDE

Entrega de snippets, wireframes y configuraciones de tracking para la web de Chufru (tema Río de Tienda Nube).

## Contenido

- `web/home.html`: secciones personalizadas para la home minorista.
- `web/pdp.html`: estructura de la PDP con galería, CTA sticky y cross-sell.
- `web/mayorista.html`: landing de mayoristas con CTA a WhatsApp.
- `web/styles.css`: estilos complementarios respetando la identidad de Chufru.
- `wireframes/wireframes.md`: wireframes en baja fidelidad de cada vista.
- `tracking/tracking-snippets.md`: implementación sugerida para GA4 y Meta Pixel.

## Uso en Tienda Nube

1. Copiar el HTML deseado en **Personalizar > Secciones > Agregar sección > HTML personalizado**.
2. Incluir `web/styles.css` en el editor de estilos del tema o como archivo adicional en `Archivos > Agregar archivo` y enlazarlo en el layout principal.
3. Sustituir URLs de imágenes por recursos optimizados en WebP/AVIF de máximo 1600 px de ancho.
4. Actualizar IDs de GA4 y Meta Pixel antes de publicar.
5. Probar el flujo completo en mobile para asegurar CTA sticky y conversiones rastreadas.

## Notas de implementación

- Los botones utilizan las clases nativas `button button--primary` del tema Río.
- Las llamadas a WhatsApp adoptan el color corporativo `#25D366` tal como se especifica para el canal mayorista.
- Las secciones respetan un enfoque mobile-first con grids responsivos y tipografías sugeridas.
