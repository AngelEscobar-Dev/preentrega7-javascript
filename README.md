# Pre-entrega 7 - Simulador de Tienda (DOM y Eventos)

Proyecto correspondiente al Módulo 7 del curso de JavaScript en Coderhouse.

## Qué hace el simulador
- Renderiza dinámicamente el catálogo de productos y el carrito de compras en el DOM sin utilizar `prompt`, `alert` ni `console.log`.
- Permite agregar nuevos productos mediante un formulario sin recargar la página (`submit`).
- Filtra productos en tiempo real por nombre o categoría mediante evento de teclado (`keyup`).
- Permite comprar unidades (descontando stock y sumando al carrito con IVA incluido) y eliminar ítems del catálogo mediante eventos de clic (`click`).
- Muestra mensajes de estado y validación directamente en pantalla.

## Estructura del proyecto
- `index.html`: estructura semántica de la aplicación en la raíz.
- `css/style.css`: estilos y layout de tarjetas, formulario y mensajes de feedback.
- `js/main.js`: modelo de datos, selección de nodos, renderizado dinámico y manejo de eventos.

## Cómo ejecutarlo
1. Descargar o clonar el repositorio.
2. Abrir `index.html` en el navegador web.

## Checklist de pruebas realizadas
- Alta de producto con campos válidos y validación de campos vacíos o números negativos.
- Filtrado por teclado con coincidencias parciales en minúsculas y búsqueda sin resultados.
- Compra de unidades hasta agotar stock y bloqueo cuando el stock llega a 0.
- Eliminación de productos del catálogo y vaciado del carrito.
