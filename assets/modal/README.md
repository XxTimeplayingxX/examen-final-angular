# Modal nuevo producto

**Ubicación:** Dentro de /productos

## Resultado esperado
Nombre, categoría, precio, stock, descripción, Guardar y Cancelar.

## Requisitos de implementación
Abrir/cerrar modal reutilizable; nombre y categoría requeridos; precio >=0, stock entero >=0; mostrar errores después de touched o intento; deshabilitar Guardar inválido; simular alta local sin escribir en Supabase.

## Pruebas de aceptación
Abrir no muestra todos los errores; valores inválidos impiden guardar; guardar válido agrega tarjeta local; cancelar no cambia lista.

## Conceptos a aplicar
ng-content, FormGroup, FormControl, Validators, touched, eventos.

## Entregable
Componente Angular funcional con HTML, CSS y TypeScript propio. Incluye el código en tu repositorio individual y demuestra las pruebas durante la revisión. No se entrega solución TypeScript. Consulta la rúbrica general; los criterios por pantalla no son notas adicionales.
