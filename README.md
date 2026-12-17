# Limpiador de globos de cómic

Herramienta web para borrar el texto de los globos de páginas de cómic antes de traducirlas y maquetarlas.

Todo se procesa en tu propio navegador: las imágenes no se suben a ningún servidor.

## Cómo se usa

1. Elige las páginas desde la galería o con "Explorar archivos".
2. Presiona **Procesar imágenes**. El texto detectado aparece en verde.
3. Revisa cada página con la barra de herramientas:
   - **Lazo:** toca o arrastra para cambiar recuadros entre verde (se borra) y rojo (se conserva).
   - **Zoom:** pellizca o usa la rueda del mouse para acercarte y moverte.
   - **Borrar a mano:** arrastra un rectángulo sobre texto que no se detectó.
   - **Globo de color:** toca el fondo de un globo que no sea blanco para detectar su texto.
4. Elige PNG o JPG y descarga cada página o todas juntas en un .zip.

## Limitaciones

- La detección automática funciona con globos blancos y letras oscuras.
- Los globos negros con contorno negro y los globos con degradado pueden necesitar "Borrar a mano".
- La primera vez necesita conexión a internet para cargar la librería que arma el .zip.


