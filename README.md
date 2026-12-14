# Tómbola Digital — sorteo.almamedia.cl

Aplicación web de sorteos en vivo, en un solo archivo (`index.html`), sin servidor ni instalación.

- Carga obligatoria de participantes desde Excel (columnas TALONARIO, NÚMERO 1-10, NOMBRE, CONTACTO).
- Premios definidos antes del sorteo y sorteados en orden.
- Animación: talonario → número (ruleta) → ganador con su premio.
- Teléfonos ocultos (últimos 3 dígitos como XXX).
- Ruleta automática o manual (el operador la detiene).
- ID único por sorteo, acta imprimible/PDF con huella SHA-256 del listado y exportación a Excel.
- Memoria local: premios y ganadores sobreviven a una recarga de página.

Los datos de los participantes **no se suben a ningún servidor**: se procesan y guardan solo en el navegador de quien realiza el sorteo.

Publicado con GitHub Pages en https://sorteo.almamedia.cl
