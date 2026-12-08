# CMD Insight — Explainer

Presentación animada de 6 escenas que explica cómo funciona CMD Insight:
el problema, los formularios del jugador, el score de riesgo, el dashboard del
cuerpo técnico y la llamada a la acción.

Es un único archivo, `index.html`, sin dependencias ni paso de build.
Los logos van embebidos en el HTML; la fuente (Poppins) se carga desde Google Fonts.

## Ver en local

Abrir `index.html` en el navegador, o servir la carpeta:

```bash
npx serve .
```

## Publicación

El repo está conectado a Vercel: cada push a `main` publica en producción y
cada PR genera una vista previa.

Producción actual: https://jmg-paqueter-as-sistema-de-registro.vercel.app

## Navegación

- Avanza sola; se puede pausar con el botón o la barra espaciadora.
- Flechas ← → del teclado, swipe en celular, o los puntos de abajo.
- En celular, scrollear una escena pausa el avance automático.

## Vista previa al compartir

`og-image.png` (1200×630) es la imagen que muestran WhatsApp y las redes.
Las etiquetas `og:url` y `og:image` en `index.html` usan una URL absoluta:
**si cambia el dominio, hay que actualizarlas**. Para regenerar la imagen,
sacar una captura de 1200×630 de la escena 1.

WhatsApp guarda la vista previa en caché: después de un cambio puede tardar
en actualizarse.

## Textos

Los textos y cifras requieren aprobación previa antes de modificarse.
