# Contrato de datos
Base: https://jqazfuxqyzodeafmjhgx.supabase.co
GET /rest/v1/exam_products: id, category_id, name, description, price, stock, image_path, active.
GET /rest/v1/exam_categories: id, name, active.
GET /rest/v1/exam_sellers y /rest/v1/exam_customers: id, name, email, phone, active.
Los ID son números; active es booleano; image_path y phone pueden ser null.
Filtros PostgREST disponibles: select, order, eq. Prueba con Postman. Todas las tablas comerciales son de solo lectura para estudiantes.
Autenticación: Supabase Auth con correo y contraseña. Solicita usuario individual y clave publicable al docente. No publiques contraseñas ni tokens. Nunca uses service_role.
Imágenes: /storage/v1/object/public/exam-products/{image_path}. El bucket admite JPEG, PNG y WebP hasta 5 MB. creación real aislada por usuario según la nueva guía
Portal: exam_sessions contiene starts_at y ends_at; exam_hints contiene module, release_minutes y body. RLS restringe el acceso a pistas según hora del servidor. exam_submissions acepta una entrega por sesión y usuario autenticado durante la ventana del examen. Campos: session_id, repository_url, description, favorite_topic, used_ai, ai_details. El usuario se asigna mediante auth.uid().

## Actualización: creación real de productos
La actividad de modal ahora permite subir una imagen y crear un producto propio en Supabase. Los datos originales siguen protegidos y cada alumno ve sus productos más los originales. Los requisitos anteriores de simulación local quedan sustituidos por este flujo. Ver [guía actualizada](CREAR_PRODUCTO.md). La colección incluye cuatro peticiones nuevas; la clave publicable está preconfigurada. No cambia la rúbrica de 100 puntos.
