# Rayito de Sol — copia de prueba alimentada por hoja

Publicar TODO este paquete en un repo de prueba con GitHub Pages (rama main, raíz).
No publicar en el repo en vivo de Rayito.

- Hoja: https://docs.google.com/spreadsheets/d/1yYCZ_jwMAUkleoKobF1mR_Ab3sFJWCoJW0gskCNb7Ps/edit
- La página lee la pestaña Productos por GViz JSONP al abrirse.
- Si la hoja falla o tarda más de 4 segundos, usa el catálogo incrustado de respaldo.
- Las fotos NO van duplicadas: PHOTO_BASE apunta a https://mis-negocios.github.io/rayito-de-sol/fotos/
- Para comprobar la fuente en el navegador: document.documentElement.dataset.catalogoFuente
  debe decir "hoja" o "respaldo".
- Prueba sugerida: cambiar un precio en la hoja, recargar la copia y verificar;
  después devolver el precio original.
