# Productos

**Ubicación:** /productos

## Resultado esperado
Imagen, nombre, categoría, precio, stock, estado, buscador y Ver detalle.

## Requisitos de implementación
Consumir exam_products y exam_categories; mostrar datos reales y marcador si image_path es null; filtrar ignorando mayúsculas y espacios; mostrar carga, error y vacío; indicar stock agotado; deshabilitar detalle si inactivo.

## Pruebas de aceptación
Al abrir aparecen los registros de Supabase; buscar monitor muestra coincidencias; búsqueda inexistente muestra mensaje; stock 0 indica Agotado; producto inactivo no permite detalle; limpiar búsqueda restaura listado.

## Conceptos a aplicar
Interfaces, HttpClient, subscribe (next/error), @for, @if, ngModel, property/event binding.

## Entregable
Componente Angular funcional con HTML, CSS y TypeScript propio. Incluye el código en tu repositorio individual y demuestra las pruebas durante la revisión. No se entrega solución TypeScript. Consulta la rúbrica general; los criterios por pantalla no son notas adicionales.

## Maqueta visual actualizada
El template incluye ejemplos estáticos para mostrar la distribución y estados. Reemplaza las tarjetas/filas repetidas por una representación dinámica de los registros de Supabase. Conserva las clases vmt-* de styles.css global. No uses los valores estáticos como datos de negocio.
El elemento img está oculto inicialmente como marcador: el estudiante debe enlazar la URL real, mostrar la imagen cuando exista y ocultar el placeholder. El botón deshabilitado y las variantes de badge son ejemplos visuales, no lógica.
