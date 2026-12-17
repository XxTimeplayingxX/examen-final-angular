# Configuración

**Ubicación:** /configuracion

## Resultado esperado
Nombre de categoría, estado, filtro Todos/Activos/Inactivos.

## Requisitos de implementación
Consumir exam_categories; mostrar catálogo; filtrar por estado; usar categorías obtenidas de API en el modal.

## Pruebas de aceptación
Todos muestra todos los registros; Activos solo activos; Inactivos muestra vacío si no hay registros; selector del modal usa categorías reales.

## Conceptos a aplicar
Catálogos, servicios, @for, select, eventos.

## Entregable
Componente Angular funcional con HTML, CSS y TypeScript propio. Incluye el código en tu repositorio individual y demuestra las pruebas durante la revisión. No se entrega solución TypeScript. Consulta la rúbrica general; los criterios por pantalla no son notas adicionales.

## Maqueta visual actualizada
El template incluye ejemplos estáticos para mostrar la distribución y estados. Reemplaza las tarjetas/filas repetidas por una representación dinámica de los registros de Supabase. Conserva las clases vmt-* de styles.css global. No uses los valores estáticos como datos de negocio.
La presentación actual es en tarjetas, no tabla. El conteo de productos asociados se calcula con los datos de productos. El botón de cambio de estado es una simulación local opcional: no debe escribir en las tablas compartidas. Las descripciones de categoría del prototipo no existen en el contrato de datos y no son obligatorias.
