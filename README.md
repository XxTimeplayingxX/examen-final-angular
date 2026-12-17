# VMT Store | Examen final Angular
17 de diciembre de 2026 — Bootcamp Viamatica

## Objetivo
Completar una tienda administrativa en Angular a partir de HTML y CSS. El código TypeScript, bindings, servicios y lógica son responsabilidad del estudiante. No se evalúa diseño gráfico.

## Módulos
- Login: correo, contraseña, errores y cierre de sesión mediante Supabase Auth.
- Productos: imagen, nombre, categoría, precio, stock, estado, búsqueda y detalle por ID.
- Vendedores y clientes: nombre, correo, teléfono, estado, filtro y listado.
- Configuración: catálogo de categorías, listado y filtro por estado.
- Modal reutilizable: formulario de producto con validación; simulación local de guardado, sin alterar los datos compartidos.

## API
Proyecto: https://jqazfuxqyzodeafmjhgx.supabase.co
Base REST: /rest/v1/. Solicita al profesor la clave publicable y tu cuenta individual. Usa apikey y el JWT de sesión en Authorization: Bearer. Nunca uses service_role. Prueba en Postman antes de Angular.
Tablas: exam_products, exam_categories, exam_sellers, exam_customers. Son de solo lectura para estudiantes. Los datos son ficticios.
Imágenes: bucket exam-products, ruta pública /storage/v1/object/public/exam-products/{image_path}. Si no hay imagen, muestra un marcador.
## Entrega
Repositorio individual, instrucciones de ejecución y formulario de reflexión. Consulta [guía](docs/EXAMEN.md) y [contrato](docs/API.md). Las pistas se liberan desde el servidor cada 30 minutos tras el inicio oficial.
