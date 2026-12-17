# Checklist de entrega individual

- [ ] Login: requisitos y pruebas de [guía](../assets/login/README.md) completados.
- [ ] Productos: requisitos y pruebas de [guía](../assets/productos/README.md) completados.
- [ ] Detalle del producto: requisitos y pruebas de [guía](../assets/detalle/README.md) completados.
- [ ] Clientes: requisitos y pruebas de [guía](../assets/clientes/README.md) completados.
- [ ] Vendedores: requisitos y pruebas de [guía](../assets/vendedores/README.md) completados.
- [ ] Configuración: requisitos y pruebas de [guía](../assets/configuracion/README.md) completados.
- [ ] Modal nuevo producto: requisitos y pruebas de [guía](../assets/modal/README.md) completados.
- [ ] Interceptor centralizado y limitado al origen de Supabase.
- [ ] Proyecto compila y se ejecuta con instrucciones del README.
- [ ] Repositorio individual con HTML/CSS/TS, rutas, interfaces, servicios y configuración de ejemplo sin secretos.
- [ ] Reflexión [ENTREGA.md](ENTREGA.md) completada y enviada por el canal indicado por el profesor.
- [ ] Demostración de código y explicación de decisiones.

## Opcionales
Guard, ordenamiento, inputs/outputs, indicador global de carga, ciclo de vida, persistencia segura de sesión. No sustituyen requisitos básicos.

## Navbar y composición de pantallas
Los assets son fragmentos HTML de componentes, no documentos completos. Integrar el [Navbar reutilizable](../assets/navbar/README.md) una sola vez en el layout interno, sin repetirlo en cada pantalla. Login no muestra navbar. Los estilos globales se cargan una sola vez. La navegación, el cierre de sesión y la composición de componentes son responsabilidad del estudiante.

## Actualización: creación real de productos
La actividad de modal ahora permite subir una imagen y crear un producto propio en Supabase. Los datos originales siguen protegidos y cada alumno ve sus productos más los originales. Los requisitos anteriores de simulación local quedan sustituidos por este flujo. Ver [guía actualizada](CREAR_PRODUCTO.md). La colección incluye cuatro peticiones nuevas; la clave publicable está preconfigurada. No cambia la rúbrica de 100 puntos.
