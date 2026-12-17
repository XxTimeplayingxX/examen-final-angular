# Requisitos y pruebas por pantalla

## Login — /login
**Datos:** Correo, contraseña, botón Ingresar, mensaje de error.

**Requisitos:** Validar correo y contraseña requerida; deshabilitar botón inválido; iniciar sesión con Supabase Auth; mostrar errores; navegar a productos; cerrar sesión desde menú.

**Pruebas:** Formulario vacío: botón deshabilitado. Correo inválido: no permite ingresar. Credenciales erróneas: mensaje. Credenciales válidas: navega a productos.

**Conceptos:** FormGroup, FormControl, Validators, HttpClient, Router.

[Maqueta y guía](../assets/login/README.md)

## Productos — /productos
**Datos:** Imagen, nombre, categoría, precio, stock, estado, buscador y Ver detalle.

**Requisitos:** Consumir exam_products y exam_categories; mostrar datos reales y marcador si image_path es null; filtrar ignorando mayúsculas y espacios; mostrar carga, error y vacío; indicar stock agotado; deshabilitar detalle si inactivo.

**Pruebas:** Al abrir aparecen los registros de Supabase; buscar monitor muestra coincidencias; búsqueda inexistente muestra mensaje; stock 0 indica Agotado; producto inactivo no permite detalle; limpiar búsqueda restaura listado.

**Conceptos:** Interfaces, HttpClient, subscribe (next/error), @for, @if, ngModel, property/event binding.

[Maqueta y guía](../assets/productos/README.md)

## Detalle del producto — /productos/:id
**Datos:** Imagen, nombre, descripción, categoría, precio, stock, estado y Volver.

**Requisitos:** Navegar desde tarjeta usando ID; consultar producto por ID; manejar carga, error y producto inexistente; regresar al listado.

**Pruebas:** Abrir dos productos distintos muestra información correspondiente; ID inexistente muestra mensaje; Volver retorna al listado.

**Conceptos:** Router, ActivatedRoute, parámetros, servicios.

[Maqueta y guía](../assets/detalle/README.md)

## Clientes — /clientes
**Datos:** Nombre, correo, teléfono, estado y buscador.

**Requisitos:** Consumir exam_customers; presentar tabla y estado; buscar por nombre ignorando mayúsculas y espacios; manejar carga, error y vacío.

**Pruebas:** Los clientes provienen de API; búsqueda filtra; borrar búsqueda restaura; cliente inactivo distinguible.

**Conceptos:** Servicios, interfaces, @for, @if, ngModel.

[Maqueta y guía](../assets/clientes/README.md)

## Vendedores — /vendedores
**Datos:** Nombre, correo, teléfono, estado y buscador.

**Requisitos:** Consumir exam_sellers; mostrar tarjetas o tabla; filtrar por nombre; diferenciar estado; manejar carga, error y vacío.

**Pruebas:** La pantalla muestra vendedores de API; filtro y estado funcionan; ningún dato comercial está quemado en TS.

**Conceptos:** Servicios, interfaces, componentes reutilizables, bindings.

[Maqueta y guía](../assets/vendedores/README.md)

## Configuración — /configuracion
**Datos:** Nombre de categoría, estado, filtro Todos/Activos/Inactivos.

**Requisitos:** Consumir exam_categories; mostrar catálogo; filtrar por estado; usar categorías obtenidas de API en el modal.

**Pruebas:** Todos muestra todos los registros; Activos solo activos; Inactivos muestra vacío si no hay registros; selector del modal usa categorías reales.

**Conceptos:** Catálogos, servicios, @for, select, eventos.

[Maqueta y guía](../assets/configuracion/README.md)

## Modal nuevo producto — Dentro de /productos
**Datos:** Nombre, categoría, precio, stock, descripción, Guardar y Cancelar.

**Requisitos:** Abrir/cerrar modal reutilizable; nombre y categoría requeridos; precio >=0, stock entero >=0; mostrar errores después de touched o intento; deshabilitar Guardar inválido; creación real aislada por usuario según la nueva guía.

**Pruebas:** Abrir no muestra todos los errores; valores inválidos impiden guardar; guardar válido agrega tarjeta local; cancelar no cambia lista.

**Conceptos:** ng-content, FormGroup, FormControl, Validators, touched, eventos.

[Maqueta y guía](../assets/modal/README.md)

## Requisito transversal: interceptor HTTP
Centralizar apikey y Authorization con JWT vigente únicamente hacia el origen de Supabase asignado. La petición de login no necesita un JWT previo. No enviar credenciales a otras URLs. Demostrar con Network y una solicitud externa sin datos sensibles.

## Navegación
Menú con Productos, Clientes, Vendedores y Configuración; cierre de sesión. Proteger rutas mediante guard es una extensión opcional.

## Navbar y composición de pantallas
Los assets son fragmentos HTML de componentes, no documentos completos. Integrar el [Navbar reutilizable](../assets/navbar/README.md) una sola vez en el layout interno, sin repetirlo en cada pantalla. Login no muestra navbar. Los estilos globales se cargan una sola vez. La navegación, el cierre de sesión y la composición de componentes son responsabilidad del estudiante.

## Actualización: creación real de productos
La actividad de modal ahora permite subir una imagen y crear un producto propio en Supabase. Los datos originales siguen protegidos y cada alumno ve sus productos más los originales. Los requisitos anteriores de simulación local quedan sustituidos por este flujo. Ver [guía actualizada](CREAR_PRODUCTO.md). La colección incluye cuatro peticiones nuevas; la clave publicable está preconfigurada. No cambia la rúbrica de 100 puntos.
