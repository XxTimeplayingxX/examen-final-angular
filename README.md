# VMT Store | Examen final Angular
17 de diciembre de 2026 — Bootcamp Viamatica

## Prototipo visual desplegado

[**Abrir VMT Store — aplicación de referencia**](https://vmt-store-machete.ai.studio/)

Utiliza este prototipo para conocer el resultado visual esperado, explorar las pantallas y reconocer componentes reutilizables. Es una referencia de interfaz con datos simulados; tu entrega debe implementar la lógica en Angular y consumir los datos reales de Supabase. No se exige reproducir exactamente el diseño ni copiar el código del prototipo.

## Objetivo
Completar una tienda administrativa en Angular a partir de HTML y CSS. El código TypeScript, bindings, servicios y lógica son responsabilidad del estudiante. No se evalúa diseño gráfico.

## Módulos
- Login: correo, contraseña, errores y cierre de sesión mediante Supabase Auth.
- Productos: imagen, nombre, categoría, precio, stock, estado, búsqueda y detalle por ID.
- Vendedores y clientes: nombre, correo, teléfono, estado, filtro y listado.
- Configuración: catálogo de categorías, listado y filtro por estado.
- Modal reutilizable: formulario de producto con validación; creación real aislada por usuario según la nueva guía.

## API
Proyecto: https://jqazfuxqyzodeafmjhgx.supabase.co
Base REST: /rest/v1/. Solicita al profesor la clave publicable y tu cuenta individual. Usa apikey y el JWT de sesión en Authorization: Bearer. Nunca uses service_role. Prueba en Postman antes de Angular.
Tablas: exam_products, exam_categories, exam_sellers, exam_customers. Son de solo lectura para estudiantes. Los datos son ficticios.
Imágenes: bucket exam-products, ruta pública /storage/v1/object/public/exam-products/{image_path}. Si no hay imagen, muestra un marcador.
## Entrega
Repositorio individual, instrucciones de ejecución y formulario de reflexión. Consulta [guía](docs/EXAMEN.md) y [contrato](docs/API.md). Las pistas se liberan desde el servidor cada 30 minutos tras el inicio oficial.

## Empieza aquí
1. [Enunciado y rúbrica](docs/EXAMEN.md)
2. [Colección Postman e instrucciones](postman/README.md)
3. [Requisitos y pruebas de cada pantalla](docs/PANTALLAS.md)
4. [Maquetas HTML/CSS](assets/)
5. [Checklist de entrega](docs/CHECKLIST.md)
6. [Formulario de reflexión](docs/ENTREGA.md)

Orden sugerido (120 minutos): Postman 15 min, login 15, productos 25, detalle 15, personas y catálogos 15, modal e interceptor 20, entrega 15. El profesor confirmará la duración y el horario. Los ejercicios opcionales no reemplazan los requisitos básicos.

## Navbar y composición de pantallas
Los assets son fragmentos HTML de componentes, no documentos completos. Integrar el [Navbar reutilizable](assets/navbar/README.md) una sola vez en el layout interno, sin repetirlo en cada pantalla. Login no muestra navbar. Los estilos globales se cargan una sola vez. La navegación, el cierre de sesión y la composición de componentes son responsabilidad del estudiante.

## Actualización: creación real de productos
La actividad de modal ahora permite subir una imagen y crear un producto propio en Supabase. Los datos originales siguen protegidos y cada alumno ve sus productos más los originales. Los requisitos anteriores de simulación local quedan sustituidos por este flujo. Ver [guía actualizada](docs/CREAR_PRODUCTO.md). La colección incluye cuatro peticiones nuevas; la clave publicable está preconfigurada. No cambia la rúbrica de 100 puntos.
