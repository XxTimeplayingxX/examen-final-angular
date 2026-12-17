# Estructura sugerida
Organiza src/app en core (auth, servicios, interceptores), shared (tarjeta, modal), features (login, productos, detalle, clientes, vendedores, configuracion).
Cada módulo debe separar HTML, CSS y TypeScript. Los assets de este repositorio son HTML/CSS estáticos; adapta a los componentes Angular. No contienen soluciones ni directivas Angular.
Rutas sugeridas: /login, /productos, /productos/:id, /clientes, /vendedores, /configuracion.
Conceptos: interpolación, property/event/two-way binding, @if, @for, inputs/outputs, ciclo de vida, rutas, ng-content, formularios reactivos, interfaces, servicios, HttpClient, RxJS e interceptores.
