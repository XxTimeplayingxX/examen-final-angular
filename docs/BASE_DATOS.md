# Guía de base de datos — VMT Store
## Objetivo
Comprender el contrato de la API antes de programar Angular. Supabase ofrece PostgreSQL, Auth, REST API y Storage. Postman permite probar el contrato sin escribir código Angular.
## Modelo
```mermaid
erDiagram
 EXAM_CATEGORIES ||--o{ EXAM_PRODUCTS : clasifica
 EXAM_CATEGORIES {
 bigint id PK
 text name
 boolean active
 }
 EXAM_PRODUCTS {
 bigint id PK
 bigint category_id FK
 text name
 text description
 numeric price
 integer stock
 text image_path
 boolean active
 }
 EXAM_CUSTOMERS {
 bigint id PK
 text name
 text email
 text phone
 boolean active
 }
 EXAM_SELLERS {
 bigint id PK
 text name
 text email
 text phone
 boolean active
 }
```
PK identifica un registro; FK referencia otra tabla. Cada producto pertenece a una categoría; una categoría puede tener varios productos. Clientes y vendedores son independientes en este modelo.
## Diccionario
- exam_products: id y category_id bigint, name y description text, price numeric(10,2), stock integer, image_path text nullable, active boolean. Precio y stock no negativos.
- exam_categories: id bigint, name text único, active boolean.
- exam_customers y exam_sellers: id bigint, name text, email text único, phone text nullable, active boolean.
- exam_sessions: id, title, starts_at, ends_at; horario del examen.
- exam_hints: id, session_id, module, release_minutes, body; ayudas disponibles según hora del servidor.
- exam_submissions: id, session_id, user_id, repository_url, description, favorite_topic, used_ai, ai_details, created_at. Una entrega por usuario y sesión.
- auth.users: autenticación gestionada por Supabase; no consultar directamente desde Angular.
## Datos de prueba
Hay seis productos: audífonos (15 unidades), monitor (4), teclado (0), mouse (25), lámpara (8), organizador (0 e inactivo). Stock cero y estado inactivo no significan lo mismo. Las imágenes actualmente son nulas; manejar ese caso.
## Postman
[Descargar colección](../postman/VMT_Store_Examen.postman_collection.json). Importar y completar supabase_key con la clave publicable, email y password asignados. Ejecutar login, usuario actual, productos, producto por ID, activos, productos con categoría, categorías, clientes y vendedores. Ejecutar logout al final.
Base: https://jqazfuxqyzodeafmjhgx.supabase.co
- POST /auth/v1/token?grant_type=password: obtiene sesión.
- GET /rest/v1/exam_products?select=*&order=id.asc: listado.
- GET /rest/v1/exam_products?id=eq.1&select=*: detalle (respuesta array).
- GET /rest/v1/exam_products?active=eq.true: activos.
- GET /rest/v1/exam_products?select=*,exam_categories(id,name): relación.
- GET /rest/v1/exam_categories, /rest/v1/exam_customers, /rest/v1/exam_sellers.
select elige columnas; eq compara igualdad; order ordena. Observar los tipos reales en las respuestas JSON antes de definir interfaces. apikey identifica el proyecto; Authorization Bearer contiene el JWT de sesión. Nunca usar service_role ni publicar contraseñas.
## Storage
Bucket público exam-products; JPEG, PNG y WebP, hasta 5 MiB. image_path guarda la ruta del objeto, no el binario. URL pública: https://jqazfuxqyzodeafmjhgx.supabase.co/storage/v1/object/public/exam-products/{image_path}. Si es null o falla la imagen, mostrar un marcador. Actualmente el bucket está vacío y las imágenes no están asociadas. creación real aislada por usuario según la nueva guía Investigar File, MIME, FormData y previsualización.
## Seguridad
Las tablas comerciales son de solo lectura para estudiantes autenticados. creación real aislada por usuario según la nueva guía RLS restringe las ayudas por horario y las entregas a su propietario; no desactivar RLS. 
## Preguntas para la clase
1. ¿Por qué existe category_id?
2. ¿En qué se diferencian stock cero y active false?
3. ¿Qué devuelve un ID inexistente?
4. ¿Por qué debemos autenticar antes de consultar?
5. ¿Qué diferencia hay entre guardar una imagen y guardar su ruta?
6. ¿Qué componentes pueden reutilizarse entre clientes y vendedores?
## Referencias
- https://supabase.com/docs/guides/api
- https://supabase.com/docs/guides/storage
- https://supabase.com/docs/guides/auth
No se incluyen soluciones Angular.

## Actualización: creación real de productos
La actividad de modal ahora permite subir una imagen y crear un producto propio en Supabase. Los datos originales siguen protegidos y cada alumno ve sus productos más los originales. Los requisitos anteriores de simulación local quedan sustituidos por este flujo. Ver [guía actualizada](CREAR_PRODUCTO.md). La colección incluye cuatro peticiones nuevas; la clave publicable está preconfigurada. No cambia la rúbrica de 100 puntos.
