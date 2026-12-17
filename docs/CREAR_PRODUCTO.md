# Crear producto con imagen — reto de Angular
## Flujo obligatorio para esta actividad
1. Autenticarse y obtener el ID del usuario y JWT.
2. Obtener categorías desde la API. Completar el formulario reactivo.
3. Elegir imagen, validar JPEG/PNG/WebP y máximo 5 MiB; generar nombre único ASCII con extensión minúscula. No usar el nombre original sin normalizar.
4. Previsualizar localmente imagen y campos antes de enviar. Investigar File, FileReader o URL.createObjectURL (liberar URL al reemplazar/destruir), valueChanges y validadores.
5. Al confirmar, subir archivo binario a POST /storage/v1/object/exam-products/students/{user_id}/{filename}. Enviar apikey, Authorization Bearer JWT, Content-Type del archivo, x-upsert:false. No enviar JSON/base64 al endpoint binario.
6. Si la subida es exitosa, usar la ruta relativa students/{user_id}/{filename} como image_path. La URL pública es {supabase_url}/storage/v1/object/public/exam-products/{image_path}.
7. Enviar POST /rest/v1/exam_products con JSON, apikey, JWT, Content-Type application/json y Prefer: return=representation. Campos: category_id, name, description, price, stock, image_path, active. No enviar id, created_by ni image_url; los genera el servidor. Respuesta esperada 201 y array con producto e image_url.
8. Actualizar listado desde GET y visualizar image_url. Si falla la creación después de cargar el archivo, informar y permitir reintentar solo el POST del producto con la misma ruta; no subir otra copia. No hay permisos de eliminación para estudiantes.
## HTML/CSS entregados
Copiar index.html al componente modal y usar styles.css global actualizado. El layout contiene formulario, selector de archivos, tarjeta de previsualización y un bloque de datos a enviar. No contiene bindings ni TypeScript. Mostrar campos del formulario en la tarjeta conforme cambian, sin enviar nada hasta confirmar; mostrar en el bloque JSON los datos de producto previstos (sin JWT, contraseña ni binario). La ruta definitiva se conoce al preparar/subir el archivo. El input file no se debe tratar como un input de texto.
## Validaciones
Nombre y categoría requeridos; precio no negativo; stock entero no negativo; imagen requerida y válida. Deshabilitar Guardar si inválido o durante envío; no mostrar todos los errores al abrir; mostrar progreso/estado y mensajes de error. Evitar doble envío. Cancelar antes de guardar no genera peticiones.
## Seguridad
Los seis productos originales son compartidos. Cada estudiante solo lee los originales y sus productos nuevos; no modifica ni elimina los existentes. El bucket es público para descargar imágenes, pero la subida se limita a la carpeta del usuario autenticado. No cargar datos privados ni imágenes personales. No se permite sobrescribir archivos. 
## Postman
Importar la colección actualizada, ejecutar login, luego carpeta Crear producto e imagen. Seleccionar manualmente archivo en Body > binary y configurar image_filename único e image_content_type (image/png, image/jpeg o image/webp). Ejecutar pasos 1–4. El token, user_id y ruta se almacenan mediante scripts. No compartir tokens.
## Pruebas de aceptación
- Cambiar nombre, precio, stock y categoría actualiza la tarjeta antes de guardar.
- Elegir imagen válida muestra vista previa; archivo inválido se rechaza.
- Cancelar no crea producto.
- Guardar válido crea producto con URL real; recargar listado lo conserva.
- Error de subida no crea producto; error de creación se comunica sin duplicar carga.
- Otro estudiante no puede consultar el registro creado ni subir a la carpeta ajena.
## Conceptos a investigar
FormGroup, FormControl, validaciones, valueChanges, File, Blob, URL.createObjectURL, HttpClient, secuencia de peticiones RxJS, estados loading/error, Storage y RLS. No se entrega implementación Angular.
