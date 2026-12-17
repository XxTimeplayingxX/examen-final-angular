# Postman

[Descargar colección JSON](https://raw.githubusercontent.com/XxTimeplayingxX/examen-final-angular/main/postman/VMT_Store_Examen.postman_collection.json)

1. Guarda el JSON e impórtalo con Import en Postman.
2. En Variables completa supabase_key (clave publicable), email y password asignados por el profesor. No uses service_role.
3. Ejecuta Iniciar sesión. El script guarda access_token automáticamente si la respuesta es exitosa.
4. Ejecuta las consultas GET y observa la estructura JSON, los estados HTTP y los parámetros. Cambia product_id para probar detalles.
5. Ejecuta Cerrar sesión al finalizar. No compartas ni exportes credenciales/tokens.

La URL del proyecto ya está configurada. Las tablas comerciales son de solo lectura. Las imágenes se consultan en el bucket exam-products según image_path; si es null usa un marcador.

## Actualización: creación real de productos
La actividad de modal ahora permite subir una imagen y crear un producto propio en Supabase. Los datos originales siguen protegidos y cada alumno ve sus productos más los originales. Los requisitos anteriores de simulación local quedan sustituidos por este flujo. Ver [guía actualizada](../docs/CREAR_PRODUCTO.md). La colección incluye cuatro peticiones nuevas; la clave publicable está preconfigurada. No cambia la rúbrica de 100 puntos.
