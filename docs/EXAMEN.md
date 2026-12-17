# Examen práctico — VMT Store
Duración propuesta: 120 minutos. Calificación sobre 100. El profesor anunciará inicio y cierre.
## Reglas
Se permite consultar apuntes, documentación y utilizar IA declarando su uso. Cada estudiante debe explicar su código. No compartir soluciones entre compañeros. Trabaja en tu repositorio individual.
## Actividades
1. Login: formulario reactivo, correo válido y contraseña requerida; iniciar sesión, mostrar error y cerrar sesión.
2. Productos: consumir API con HttpClient y servicio tipado; mostrar tarjetas con @for, imagen, precio, stock y estado; búsqueda con ngModel, mensaje sin resultados, carga y error con @if; desactivar detalle de producto inactivo.
3. Detalle: ruta con ID, obtener registro correspondiente, regresar al listado; manejar ID inexistente.
4. Clientes y vendedores: consumir datos, filtrar por nombre y mostrar estado.
5. Configuración: listar categorías y filtrar por estado.
6. Modal: componente reutilizable con ng-content, FormGroup y FormControl; nombre requerido, precio y stock no negativos; mostrar errores tras touched o intento de envío; creación real aislada por usuario según la nueva guía.
7. Interceptor: adjuntar encabezados requeridos solo a solicitudes del proyecto Supabase; preservar otros destinos; manejar errores de servicio.
## Rúbrica
| Criterio | Puntos |
|---|---:|
| Componentes, interpolación, bindings y control de flujo | 20 |
| Servicios, HttpClient, interfaces y subscribe next/error | 25 |
| Rutas y detalle por ID | 15 |
| Formularios reactivos, validación y ng-content | 15 |
| Login e interceptor | 15 |
| Entrega, explicación y reflexión | 10 |
| Total | 100 |
Para cada criterio: completo y explicado 100%; funcional parcial 50%; ausente 0%. El profesor puede asignar valores intermedios según evidencia. Las pistas no descuentan puntos. Extensión opcional: ordenar, reutilizar tarjeta con inputs y outputs, y limpiar suscripciones al destruir componente. No reemplaza requisitos básicos.
## Entrega
Ver [formulario](ENTREGA.md).
## Actualización: creación real de productos
La actividad de modal ahora permite subir una imagen y crear un producto propio en Supabase. Los datos originales siguen protegidos y cada alumno ve sus productos más los originales. Los requisitos anteriores de simulación local quedan sustituidos por este flujo. Ver [guía actualizada](CREAR_PRODUCTO.md). La colección incluye cuatro peticiones nuevas; la clave publicable está preconfigurada. No cambia la rúbrica de 100 puntos.
