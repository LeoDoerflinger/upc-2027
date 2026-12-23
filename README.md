# Ingreso UPC 2027: Calendario, Checklist y Planes de Estudio

Cuaderno web estático e instalable (PWA) para seguir desde el celular o la computadora las fechas, trámites, documentación física y planes de estudio de las cuatro tecnicaturas preinscriptas en la Universidad Provincial de Córdoba (Ciclo Lectivo 2027):

- **Desarrollo y Producción de Videojuegos** (FAD, `RR N° 626/2026`, 2 años, 18 UC, 120 CRE)
- **Ciberseguridad** (FCSHE, `RR N° 477/2025`, 3 años, 29 UC, 1.376 h reloj)
- **Ciencia de Datos e Inteligencia Artificial** (FCSHE, `RR N° 0477/2024` / `RR N° 214/2026`, 3 años, 26 UC, 1.616 h reloj)
- **Programación Full Stack** (FCSHE, `RR N° 0479/2024` / `RR N° 254/2026`, 3 años, 29 UC, 1.696 h reloj)

## Características

- **Persistencia local (`localStorage`):** las casillas marcadas, el filtro para ocultar tareas completadas y el tema claro/oscuro quedan guardados en el navegador del dispositivo sin depender de servidores externos.
- **Diseño mobile-first sin desbordes:** tablas de cronograma, comparativa y planes de estudio reestructuradas automáticamente en fichas verticales en pantallas chicas, con barra de navegación inferior para uso a una mano.
- **Paleta editorial cálida (Papel Marfil y Grafito Tierra):** contraste verificado bajo WCAG AA (`>= 4.5:1`), un único acento terracota deliberado y hoja `@media print` lista para exportar o imprimir en A4.
- **Cero datos personales expuestos:** contiene únicamente fechas, requisitos, direcciones, canales públicos y planes oficiales de la UPC.

## Despliegue en Vercel

El proyecto no requiere paso de compilación (`Build Command` vacío, `Output Directory` en raíz `.`). Basta con importar el repositorio `LeoDoerflinger/upc-2027` en Vercel.
