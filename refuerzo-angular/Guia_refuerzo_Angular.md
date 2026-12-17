# VMT Academy — Guía de refuerzo Angular

Material independiente del examen VMT Store. Enfoque: comprender antes de copiar. Usa Angular standalone moderno (APIs disponibles desde Angular 19 en adelante), TypeScript y .NET 10 para el laboratorio de API propia. Ajusta nombres y rutas de los archivos generados por tu versión del CLI. No ejecutar migraciones en el proyecto Vmt fabric ni modificar el repositorio del examen.

## Cómo trabajar
- Proyecto nuevo: `ng new refuerzo-angular --routing --style=css`; `cd refuerzo-angular`; `ng serve`. Revisa Node y Angular CLI con `node -v` y `ng version` y la tabla de compatibilidad de Angular.
- Cada solución es un laboratorio independiente: copia el fragmento en archivos separados según los comentarios, importa el componente en el padre y usa su selector; si no tiene selector explícito, úsalo como componente de ruta o añádele uno. Los bloques de solución con varios lenguajes deben separarse en sus archivos respectivos; no pegar el bloque entero en TypeScript.
- Primero dibuja los datos, eventos y estados. Luego prueba en Postman, implementa el servicio y finalmente conecta la interfaz. Después explica sin mirar la solución.
- Las propuestas tienen solo HTML/CSS en el archivo HTML compañero. Copia únicamente el fragmento, sin doctype, head o body. Los estilos compartidos se copian una sola vez a styles.css. No hay lógica de Angular en las propuestas.
- Para los labs remotos, usa tu propio proyecto y credenciales de prueba; los placeholders se reemplazan localmente. Nunca publiques JWT, contraseñas ni claves secretas. No uses datos personales en un bucket público.

## Ruta sugerida
Sesión 1: módulos 1–3 (componentes y navegación). Sesión 2: 4–6 (formularios y estado). Sesión 3: 7–9 (HTTP, servicios e interceptores; dedicar más práctica). Sesión 4: 10–12 (proyección, Supabase y Storage). Sesión 5: 13–14 (API propia e integración). Avanza por evidencia de comprensión, no por velocidad.

## Método de diagnóstico de servicios
1. ¿Qué URL, método, headers, query params y body pide el contrato?
2. ¿Funciona en Postman con la misma sesión? ¿Cuál es el status y la forma real del JSON?
3. ¿Está registrado provideHttpClient? ¿El servicio retorna el observable?
4. ¿Existe suscripción o async pipe? ¿Se observa la solicitud en Network?
5. ¿Se envían los headers correctos solo al dominio correspondiente? ¿Se distingue error, vacío y carga?
6. ¿Es el problema de HTTP, tipado, lógica del componente o CORS? No imprimir tokens.

## 01. Componentes y separación de responsabilidades

Un componente combina una clase TypeScript, un template y estilos. Una pantalla organiza componentes; una tarjeta muestra una entidad. Identifica primero los datos, acciones y estados; no conviertas cada etiqueta en un componente. Interpolación muestra valores, property binding controla propiedades y event binding escucha acciones.

**Ejercicio resuelto — preparación:** Crea un proyecto nuevo con ng new refuerzo-angular --routing --style=css. Ejecuta ng serve. Genera el componente con ng g c labs/product-card. Usa el selector del componente en el padre e importa su clase en imports.

```text
// product-card.ts
import { Component } from '@angular/core';
@Component({selector:'app-product-card', standalone:true,
 template: `<article class="card"><h2>{{ name }}</h2>
 <p>Stock: {{ stock }}</p><button [disabled]="stock === 0" (click)="reserve()">Reservar</button></article>`})
export class ProductCard {
 name = 'Monitor'; stock = 2;
 reserve(){ if(this.stock > 0) this.stock--; }
}
// Padre: importa ProductCard y usa <app-product-card /> en el template.
```

**Comprueba:** ejecuta el ejemplo, cambia una entrada y explica qué capa responde.

### Ejercicios propuestos
#### 01.1 Tarjeta de cliente

- Reto: Identifica nombre, correo, estado y acción. Representa activo/inactivo y bloquea la acción cuando esté inactivo.
- Aceptación: Cambiar estado modifica el texto y el botón; no duplicar la tarjeta.
- Material: HTML compañero, sección 01.1.

#### 01.2 Inventario básico

- Reto: Identifica datos y acciones de una tarjeta de inventario. Implementa entrada y salida de unidades sin permitir negativos.
- Aceptación: Stock cero deshabilita salida; el número se actualiza inmediatamente.
- Material: HTML compañero, sección 01.2.

## 02. Inputs y outputs: comunicación padre–hijo

Input es información que el padre entrega al hijo. Output es un evento que el hijo emite para que el padre decida qué hacer. No mutar directamente un objeto recibido. input() y output() son APIs modernas; @Input y @Output/EventEmitter siguen siendo alternativas.

**Ejercicio resuelto — preparación:** Genera ng g c labs/person-card y ng g c labs/person-list. Dibuja el flujo: padre → datos → hijo; hijo → evento → padre.

```text
// person-card.ts
import { Component, input, output } from '@angular/core';
@Component({selector:'app-person-card', standalone:true,
 template:`<article><h3>{{ name() }}</h3><button (click)="selected.emit(id())">Elegir</button></article>`})
export class PersonCard {
 id = input.required<number>(); name = input.required<string>();
 selected = output<number>();
}
// person-list.ts
import { Component } from '@angular/core';
import { PersonCard } from './person-card';
@Component({selector:'app-person-list',standalone:true,imports:[PersonCard],
 template:`@for(p of people; track p.id){
 <app-person-card [id]="p.id" [name]="p.name" (selected)="choose($event)" />
 }<p>Elegido: {{ selectedId }}</p>`})
export class PersonList {
 people=[{id:1,name:'Ana'},{id:2,name:'Luis'}]; selectedId=0;
 choose(id:number){this.selectedId=id;}
}
```

**Comprueba:** ejecuta el ejemplo, cambia una entrada y explica qué capa responde.

### Ejercicios propuestos
#### 02.1 Tarjeta producto reutilizable

- Reto: Recibe producto (id, nombre, precio, stock) y emite ID al pulsar detalle. El padre mantiene la selección.
- Aceptación: Dos instancias muestran datos distintos; el hijo no cambia la lista.
- Material: HTML compañero, sección 02.1.

#### 02.2 Filtro y contador

- Reto: Crea un buscador hijo que emita el texto; el padre filtra vendedores y calcula total.
- Aceptación: Al escribir se reduce la lista; limpiar restaura todos.
- Material: HTML compañero, sección 02.2.

## 03. Router: navegación, rutas hijas y parámetros

RouterLink navega sin recargar; RouterOutlet representa el componente activo. El parámetro de ruta identifica recursos; query params describen filtros opcionales. En un layout se conserva el navbar y cambian sus rutas hijas.

**Ejercicio resuelto — preparación:** Genera componentes home, products y detail. Configura app.routes.ts y provideRouter(routes) en app.config.ts. Importa RouterLink y RouterOutlet en los componentes que los utilizan.

```text
// app.routes.ts (ajusta importaciones a los nombres generados)
import { Routes } from '@angular/router';
import { Layout } from './layout';
import { Products } from './products';
import { Detail } from './detail';
export const routes: Routes = [
 {path:'',component:Layout,children:[
  {path:'',redirectTo:'productos',pathMatch:'full'},
  {path:'productos',component:Products},
  {path:'productos/:id',component:Detail}
 ]}, {path:'**',redirectTo:'productos'}
];
// app.config.ts: providers: [provideRouter(routes)]
// App template: <router-outlet /> (import RouterOutlet)
// Layout template: <nav><a routerLink="/productos">Productos</a></nav><router-outlet />
// Products template: <a [routerLink]="['/productos', 7]">Detalle</a>
// detail.ts
import { Component, inject } from '@angular/core';
import { ActivatedRoute, RouterLink } from '@angular/router';
import { AsyncPipe } from '@angular/common';
import { map } from 'rxjs';
@Component({standalone:true,imports:[RouterLink,AsyncPipe],template:`<h2>ID: {{ id$ | async }}</h2><a routerLink="/productos">Volver</a>`})
export class Detail { id$=inject(ActivatedRoute).paramMap.pipe(map(p=>p.get('id'))); }
```

**Comprueba:** ejecuta el ejemplo, cambia una entrada y explica qué capa responde.

### Ejercicios propuestos
#### 03.1 Menú administrativo

- Reto: Implementa rutas para clientes, vendedores y configuración con navbar único.
- Aceptación: Cada enlace cambia la vista sin recargar; el menú permanece.
- Material: HTML compañero, sección 03.1.

#### 03.2 Detalle por identificador

- Reto: Navega desde una tarjeta a /clientes/:id; recupera el ID y controla inexistentes.
- Aceptación: Dos IDs muestran datos distintos; volver conserva navegación.
- Material: HTML compañero, sección 03.2.

## 04. Formularios con ngModel

FormsModule habilita two-way binding. ngModel es útil para filtros y formularios simples; dentro de form cada control necesita name o standalone. No mezclar ngModel con formControlName en el mismo input.

**Ejercicio resuelto — preparación:** Genera un componente de búsqueda. Importa FormsModule en su metadata. Prueba cambios de valor y limpieza.

```text
import { Component } from '@angular/core';
import { FormsModule } from '@angular/forms';
@Component({standalone:true,imports:[FormsModule],template:`
<input [(ngModel)]="query" placeholder="Buscar">
<button (click)="query=''">Limpiar</button>
@for(n of filtered; track n){<p>{{n}}</p>} @empty {<p>Sin resultados</p>}`})
export class SearchLab {
 query=''; names=['Monitor','Teclado','Mouse'];
 get filtered(){return this.names.filter(n=>n.toLowerCase().includes(this.query.trim().toLowerCase()));}
}
```

**Comprueba:** ejecuta el ejemplo, cambia una entrada y explica qué capa responde.

### Ejercicios propuestos
#### 04.1 Editor de perfil

- Reto: Sincroniza nombre, correo y estado con una tarjeta; agrega restablecer.
- Aceptación: Cada campo modifica la vista; restablecer vuelve a valores originales.
- Material: HTML compañero, sección 04.1.

#### 04.2 Buscador de categorías

- Reto: Filtra texto sin distinguir mayúsculas ni espacios externos.
- Aceptación: Texto inexistente muestra mensaje; limpiar restaura la colección.
- Material: HTML compañero, sección 04.2.

## 05. ReactiveFormsModule: validaciones y vista previa

FormControl mantiene valor/estado; FormGroup agrupa controles. Validators define reglas. touched indica interacción; dirty indica cambio; invalid indica incumplimiento. valueChanges emite cambios, no el valor inicial.

**Ejercicio resuelto — preparación:** Genera ng g c labs/product-form. Importa ReactiveFormsModule y JsonPipe. Prueba campos vacíos, precio negativo y el envío.

```text
import { Component } from '@angular/core';
import { ReactiveFormsModule, FormGroup, FormControl, Validators } from '@angular/forms';
import { JsonPipe } from '@angular/common';
@Component({standalone:true,imports:[ReactiveFormsModule,JsonPipe],template:`
<form [formGroup]="form" (ngSubmit)="save()">
<input formControlName="name" placeholder="Nombre">
@if(form.controls.name.touched && form.controls.name.invalid){<p>Nombre requerido</p>}
<input type="number" formControlName="price">
@if(form.controls.price.touched && form.controls.price.invalid){<p>Precio inválido</p>}
<button [disabled]="form.invalid">Guardar</button></form>
<pre>{{form.getRawValue() | json}}</pre>`})
export class ProductForm {
 form=new FormGroup({name:new FormControl('',{nonNullable:true,validators:[Validators.required]}),price:new FormControl<number|null>(0,[Validators.required,Validators.min(0)])});
 save(){if(this.form.invalid){this.form.markAllAsTouched();return;} console.log(this.form.getRawValue());}
}
```

**Comprueba:** ejecuta el ejemplo, cambia una entrada y explica qué capa responde.

### Ejercicios propuestos
#### 05.1 Registro de vendedor

- Reto: Nombre obligatorio, correo válido, teléfono opcional y estado. Muestra errores tras interacción y JSON previo.
- Aceptación: Formulario inválido no permite enviar; el JSON refleja valores actuales.
- Material: HTML compañero, sección 05.1.

#### 05.2 Formulario de producto

- Reto: Nombre y categoría requeridos, precio no negativo y stock entero no negativo. Previsualiza tarjeta.
- Aceptación: Precio negativo y stock decimal son rechazados; cancelar no guarda.
- Material: HTML compañero, sección 05.2.

## 06. Signals y estado de interfaz

signal almacena estado reactivo; set reemplaza y update transforma. computed deriva un valor sin duplicar estado. Un signal se lee con paréntesis. No sustituye HttpClient ni Observables; puede almacenar sus resultados.

**Ejercicio resuelto — preparación:** Crea un contador y una lista. Explica por qué un computed no necesita asignaciones manuales.

```text
import { Component, signal, computed } from '@angular/core';
@Component({standalone:true,template:`<button (click)="remove()">-</button>
<strong>{{quantity()}}</strong><button (click)="add()">+</button>
<p>Total: {{total()}}</p>`})
export class CounterLab {
 quantity=signal(1); price=signal(25); total=computed(()=>this.quantity()*this.price());
 add(){this.quantity.update(n=>n+1);} remove(){this.quantity.update(n=>Math.max(0,n-1));}
}
```

**Comprueba:** ejecuta el ejemplo, cambia una entrada y explica qué capa responde.

### Ejercicios propuestos
#### 06.1 Carrito de compra

- Reto: Usa signals para cantidad, precio y total derivado.
- Aceptación: Nunca cantidad negativa; total cambia sin duplicar cálculos.
- Material: HTML compañero, sección 06.1.

#### 06.2 Estado de carga

- Reto: Modela loading, error y colección; muestra estados mutuamente coherentes.
- Aceptación: Una carga nueva limpia error; vacío se distingue de error.
- Material: HTML compañero, sección 06.2.

## 07. HTTP y Postman: leer antes de programar

Método indica intención; URL identifica recurso; path param identifica un recurso; query params filtran; headers transportan metadatos/credenciales; body contiene el contenido enviado. GET normalmente no tiene body. POST puede usar JSON, multipart o binario según contrato.

**Ejercicio resuelto — preparación:** En Postman crea colección Refuerzo, variables base_url y publishable_key. GET https://postman-echo.com/get?search=monitor; después POST https://postman-echo.com/post con raw JSON ficticio. No enviar datos privados a Echo. Inspecciona status, response headers, body y tiempo.

```text
GET /rest/v1/lab_products?select=id,name,price&active=eq.true&order=name.asc
apikey: {{publishable_key}}
Authorization: Bearer {{access_token}}

POST /rest/v1/lab_products
apikey: {{publishable_key}}
Authorization: Bearer {{access_token}}
Content-Type: application/json
Prefer: return=representation

{"name":"Monitor","price":25.50,"stock":3,"active":true}

# Esperado: GET 200 y array; POST 201 y array si las políticas permiten insertar.
# 400: contrato inválido; 401: autenticación; 403: permisos; 404: recurso/endpoint;
# un filtro por ID inexistente en PostgREST puede devolver 200 y [].
```

**Comprueba:** ejecuta el ejemplo, cambia una entrada y explica qué capa responde.

### Ejercicios propuestos
#### 07.1 Inspector de petición GET

- Reto: Recrea una petición de listado en Postman y completa en la maqueta sus partes y respuesta.
- Aceptación: Diferencia query params de headers; no agrega body al GET.
- Material: HTML compañero, sección 07.1.

#### 07.2 Inspector de petición POST

- Reto: Envía un JSON ficticio a Echo; identifica Content-Type y body.
- Aceptación: Demuestra el JSON recibido y explica qué cambiaría con un archivo.
- Material: HTML compañero, sección 07.2.

## 08. Servicios y HttpClient — bloque prioritario

Un servicio encapsula acceso a datos y se inyecta con inject. HttpClient devuelve Observables fríos: la petición comienza al suscribirse. El servicio retorna el Observable; el componente gestiona la presentación. Interfaces describen el contrato, no validan JSON en runtime. HttpParams es inmutable.

**Ejercicio resuelto — preparación:** ng g s core/products; configura provideHttpClient() en app.config.ts. Usa un proyecto propio del módulo Supabase, o primero sustituye la URL por una API de prueba compatible. Completa URL y clave publicable; el JWT debe proceder de una sesión válida si la tabla exige autenticación.

```text
// core/products.ts
import { Injectable, inject } from '@angular/core';
import { HttpClient, HttpHeaders, HttpParams } from '@angular/common/http';
export interface Product {id:number;name:string;price:number;stock:number;active:boolean}
export type NewProduct=Omit<Product,'id'>;
@Injectable({providedIn:'root'})
export class ProductsService {
 private http=inject(HttpClient);
 private url='https://TU-PROYECTO.supabase.co/rest/v1/lab_products';
 private key='TU_CLAVE_PUBLICABLE';
 private headers(token:string){return new HttpHeaders({apikey:this.key,Authorization:`Bearer ${token}`});}
 list(token:string, activeOnly=false){
  let params=new HttpParams().set('select','id,name,price,stock,active').set('order','name.asc');
  if(activeOnly) params=params.set('active','eq.true');
  return this.http.get<Product[]>(this.url,{headers:this.headers(token),params});
 }
 create(token:string, data:NewProduct){return this.http.post<Product[]>(this.url,data,{headers:this.headers(token).set('Prefer','return=representation')});}
}
// app.config.ts: providers: [provideHttpClient()]
// labs/products-page.ts
import { Component, inject, signal } from '@angular/core';
import { ProductsService, Product } from '../core/products';
import { finalize } from 'rxjs';
@Component({standalone:true,template:`<button (click)="load()" [disabled]="loading()">Cargar</button>
@if(loading()){<p>Cargando...</p>} @else if(error()){<p>{{error()}}</p>}
@else {@for(p of products(); track p.id){<p>{{p.name}} · {{p.stock}}</p>} @empty {<p>Sin productos</p>}}`})
export class ProductsPage {
 private service=inject(ProductsService); private token='JWT_DE_SESION_DE_PRUEBA'; // solo ejemplo: obtener de Auth, no publicar
 products=signal<Product[]>([]); loading=signal(false); error=signal('');
 load(){this.loading.set(true);this.error.set('');
 this.service.list(this.token).pipe(finalize(()=>this.loading.set(false))).subscribe({
 next: rows=>this.products.set(rows),error:()=>this.error.set('No se pudo cargar')});}
}
```

**Comprueba:** ejecuta el ejemplo, cambia una entrada y explica qué capa responde.

### Ejercicios propuestos
#### 08.1 Servicio de clientes

- Reto: Crea interfaz según JSON real, servicio listar() y componente con next/error.
- Aceptación: Network muestra una petición al cargar; error y vacío son diferentes.
- Material: HTML compañero, sección 08.1.

#### 08.2 Servicio con filtros

- Reto: Consume productos con select, order y filtro activo; usa HttpParams sin concatenar manualmente.
- Aceptación: Network refleja filtros; el servicio retorna Observable y no se suscribe internamente.
- Material: HTML compañero, sección 08.2.

#### 08.3 Servicio POST

- Reto: Envía datos de un formulario al proyecto de práctica; actualiza listado tras 201.
- Aceptación: No realiza GET antes de confirmar POST; evita doble envío y muestra error.
- Material: HTML compañero, sección 08.3.

## 09. Interceptores: qué delegar y dónde registrarlos

Interceptor funcional recibe req y next; clona una petición inmutable y la deja continuar. Centraliza apikey, JWT, logging seguro y tratamiento transversal; el servicio conserva endpoint, método, query params, body y headers específicos como Prefer. No fuerces Content-Type global: rompe archivos y multipart.

**Ejercicio resuelto — preparación:** Genera ng g interceptor core/interceptors/supabase-auth. Registra withInterceptors en app.config.ts una sola vez. Compara Network antes/después.

```text
// core/session.ts
import { Injectable, signal } from '@angular/core';
@Injectable({providedIn:'root'})
export class Session { token=signal<string|null>(null); } // Auth debe establecer/limpiar el JWT real
// core/interceptors/supabase-auth.ts
import { HttpInterceptorFn } from '@angular/common/http';
import { inject } from '@angular/core';
import { Session } from '../session';
const BASE='https://TU-PROYECTO.supabase.co';
const KEY='TU_CLAVE_PUBLICABLE';
export const supabaseAuth:HttpInterceptorFn=(req,next)=>{
 const token=inject(Session).token();
 const url=new URL(req.url,BASE);
 if(!req.url.startsWith('https://') || url.origin!==new URL(BASE).origin) return next(req);
 const headers:Record<string,string>={apikey:KEY};
 if(token && !url.pathname.startsWith('/auth/v1/token')) headers['Authorization']=`Bearer ${token}`;
 return next(req.clone({setHeaders:headers}));
};
// app.config.ts
import { ApplicationConfig } from '@angular/core';
import { provideHttpClient, withInterceptors } from '@angular/common/http';
import { supabaseAuth } from './core/interceptors/supabase-auth';
export const appConfig:ApplicationConfig={providers:[provideHttpClient(withInterceptors([supabaseAuth]))]};
// En el servicio: http.get<Product[]>(URL,{params}); elimina headers repetidos.
```

**Comprueba:** ejecuta el ejemplo, cambia una entrada y explica qué capa responde.

### Ejercicios propuestos
#### 09.1 Comparador de headers

- Reto: Muestra una petición a Supabase y otra a una API externa; verifica que el JWT solo se agrega al origen permitido.
- Aceptación: No hay JWT ni apikey en solicitudes externas; next se ejecuta.
- Material: HTML compañero, sección 09.1.

#### 09.2 Interceptor y carga de archivos

- Reto: Clasifica headers globales frente a los específicos de cada endpoint.
- Aceptación: JSON y binario tienen Content-Type adecuado; Prefer solo en alta; no se filtran tokens.
- Material: HTML compañero, sección 09.2.

## 10. ng-content y modales reutilizables

ng-content proyecta contenido del padre dentro de un hijo. El modal controla estructura y emite cierre; el padre controla si aparece y qué formulario contiene. No incrustar un formulario de producto dentro del modal genérico.

**Ejercicio resuelto — preparación:** Genera ng g c shared/modal y un componente padre. Usa select para slots y prueba otro contenido. En producción añadir gestión de foco, Escape y restauración de foco.

```text
// modal.ts
import { Component, output } from '@angular/core';
@Component({selector:'app-modal',standalone:true,template:`
<div class="overlay"><section role="dialog" aria-label="Diálogo" class="card">
<header><ng-content select="[modal-title]"/><button (click)="closed.emit()">Cerrar</button></header>
<ng-content/><footer><ng-content select="[modal-actions]"/></footer></section></div>`})
export class Modal {closed=output<void>();}
// parent.ts
import { Component, signal } from '@angular/core';
import { Modal } from './modal';
@Component({standalone:true,imports:[Modal],template:`<button (click)="open.set(true)">Abrir</button>
@if(open()){<app-modal (closed)="open.set(false)"><h2 modal-title>Confirmar</h2>
<p>¿Deseas continuar?</p><button modal-actions (click)="open.set(false)">Aceptar</button></app-modal>}`})
export class Parent {open=signal(false);}
```

**Comprueba:** ejecuta el ejemplo, cambia una entrada y explica qué capa responde.

### Ejercicios propuestos
#### 10.1 Modal de cliente

- Reto: Usa un modal genérico y proyecta el formulario de cliente; cierre desde el hijo y cancelación desde padre.
- Aceptación: Abrir/cerrar funciona sin duplicar estructura; cancelar no guarda.
- Material: HTML compañero, sección 10.1.

#### 10.2 Modal de confirmación

- Reto: Reutiliza exactamente el mismo componente para confirmar una acción distinta.
- Aceptación: El contenido cambia sin modificar el modal; aceptar y cancelar emiten decisiones.
- Material: HTML compañero, sección 10.2.

## 11. Supabase: crear base de datos y API propia de práctica

Supabase ofrece PostgreSQL, Auth y una REST API derivada de tablas. PK identifica; FK relaciona; RLS restringe filas y GRANT permite operaciones. Una clave publicable identifica la aplicación, no sustituye el JWT. No usar service_role ni desactivar RLS.

**Ejercicio resuelto — preparación:** Cada alumno crea un proyecto personal de práctica (revisar límites/costos), crea usuario de prueba en Authentication, copia URL y clave publicable en Connect, ejecuta SQL en SQL Editor. Nunca ejecutar en Vmt fabric ni en la BD del examen.

```text
-- SQL para un proyecto de práctica NUEVO
create table public.lab_products (
 id bigint generated always as identity primary key,
 name text not null check(length(trim(name))>0),
 price numeric(10,2) not null check(price>=0),
 stock integer not null check(stock>=0),
 active boolean not null default true,
 owner_id uuid not null default auth.uid() references auth.users(id)
);
alter table public.lab_products enable row level security;
revoke all on public.lab_products from anon,authenticated;
grant select on public.lab_products to authenticated;
grant insert(name,price,stock,active) on public.lab_products to authenticated;
grant usage on sequence public.lab_products_id_seq to authenticated;
create policy lab_read on public.lab_products for select to authenticated using(owner_id=(select auth.uid()));
create policy lab_insert on public.lab_products for insert to authenticated with check(owner_id=(select auth.uid()));
-- Postman: POST /auth/v1/token?grant_type=password con apikey, JSON email/password.
-- Copiar access_token al header Bearer; POST /rest/v1/lab_products con name,price,stock,active.
-- Después GET /rest/v1/lab_products?select=* para verificar persistencia.
```

**Comprueba:** ejecuta el ejemplo, cambia una entrada y explica qué capa responde.

### Ejercicios propuestos
#### 11.1 Base de datos de biblioteca

- Reto: Diseña tablas categorías y libros con PK/FK, dueño y RLS. Crea API REST en proyecto propio y documenta GET y POST.
- Aceptación: Dos usuarios no leen registros privados ajenos; FK inválida se rechaza.
- Material: HTML compañero, sección 11.1.

#### 11.2 API de tareas

- Reto: Crea tabla de tareas por usuario con título y completada; prueba creación y listado en Postman.
- Aceptación: Sin token no hay acceso; tras recarga los registros permanecen.
- Material: HTML compañero, sección 11.2.

## 12. Storage: bucket, archivo y URL pública

Storage guarda archivos, PostgreSQL guarda rutas. Un bucket público permite descarga pública, no escritura libre. Valida tamaño y MIME, usa nombres únicos y limita escritura a carpeta propia. La vista previa local no requiere subir el archivo.

**Ejercicio resuelto — preparación:** En proyecto de práctica crea bucket lab-images público (solo imágenes ficticias), máximo 5 MiB, MIME JPEG/PNG/WebP desde Dashboard. Ejecuta política. En Postman usa Body binary, nombre único y Content-Type real.

```text
-- Política en proyecto propio (bucket creado en Dashboard)
create policy lab_upload on storage.objects for insert to authenticated
with check(bucket_id='lab-images' and (storage.foldername(name))[1]=(select auth.uid())::text);
-- POST /storage/v1/object/lab-images/{user_id}/{unique_filename}
-- Headers: apikey, Authorization Bearer, Content-Type image/png, x-upsert false
-- Body: binary (archivo PNG). GET público: /storage/v1/object/public/lab-images/{ruta}
// Angular: ejemplo de componente para preview local; no sube automáticamente.
import { Component, OnDestroy } from '@angular/core';
@Component({standalone:true,template:`<input type="file" accept="image/png,image/jpeg,image/webp" (change)="pick($event)">
@if(preview){<img [src]="preview" width="180" alt="Vista previa">}<p>{{error}}</p>`})
export class PreviewLab implements OnDestroy {
 file:File|null=null; preview=''; error='';
 pick(e:Event){this.clear();this.error='';const f=(e.target as HTMLInputElement).files?.[0];if(!f)return;
 if(!['image/png','image/jpeg','image/webp'].includes(f.type)||f.size>5*1024*1024){this.error='Archivo inválido';return;}
 this.file=f;this.preview=URL.createObjectURL(f);}
 clear(){if(this.preview)URL.revokeObjectURL(this.preview);this.preview='';this.file=null;}
 ngOnDestroy(){this.clear();}
}
// Servicio (después de configurar interceptor):
// upload(file:File, path:string){return this.http.post<{Key:string}>(BASE+'/storage/v1/object/lab-images/'+path,file,{headers:{'Content-Type':file.type,'x-upsert':'false'}});}
// Ruta = user_id + '/' + crypto.randomUUID() + extensión validada; URL pública se arma con esa ruta.
// Para asociar al registro: añade image_path a tu tabla y permiso INSERT de esa columna; valida propiedad en RLS.
```

**Comprueba:** ejecuta el ejemplo, cambia una entrada y explica qué capa responde.

### Ejercicios propuestos
#### 12.1 Previsualizar archivo

- Reto: Selecciona imagen, valida MIME y tamaño, permite quitar/reemplazar. No enviar automáticamente.
- Aceptación: Archivo inválido muestra error; cancelar no genera petición.
- Material: HTML compañero, sección 12.1.

#### 12.2 Subir y asociar producto

- Reto: Carga archivo a carpeta propia, guarda ruta con producto y muestra URL pública; usa proyecto personal.
- Aceptación: Si falla subida no se crea producto; recargar recupera URL; no sobrescribe archivos.
- Material: HTML compañero, sección 12.2.

## 13. API propia en .NET y CORS

Origen = esquema + host + puerto. Angular localhost:4200 y API localhost:5080 son orígenes diferentes. CORS es una regla del navegador; Postman puede funcionar aunque el navegador bloquee la respuesta. El backend autoriza orígenes; no se arregla añadiendo Access-Control-Allow-Origin desde Angular.

**Ejercicio resuelto — preparación:** Instala SDK .NET compatible (ejemplo .NET 10), dotnet new web -n RefuerzoApi, reemplaza Program.cs, dotnet run --urls http://localhost:5080. Prueba primero Postman, luego Angular.

```text
// Program.cs — API mínima de práctica, datos en memoria
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddCors(options => options.AddPolicy("AngularLocal", p =>
 p.WithOrigins("http://localhost:4200").AllowAnyHeader().AllowAnyMethod()));
var app = builder.Build();
app.UseCors("AngularLocal");
var products = new List<Product> { new(1,"Monitor",120,4) };
app.MapGet("/api/products", () => Results.Ok(products));
app.MapGet("/api/products/{id:int}", (int id) => {
 var p = products.Find(x=>x.Id==id);
 return p is null ? Results.NotFound() : Results.Ok(p);
});
app.MapPost("/api/products", (CreateProduct dto) => {
 if(string.IsNullOrWhiteSpace(dto.Name)||dto.Price<0||dto.Stock<0) return Results.BadRequest("Datos inválidos");
 var p = new Product(products.Count+1,dto.Name,dto.Price,dto.Stock); products.Add(p);
 return Results.Created($"/api/products/{p.Id}",p);
});
app.Run();
record Product(int Id,string Name,decimal Price,int Stock);
record CreateProduct(string Name,decimal Price,int Stock);
// Postman GET http://localhost:5080/api/products
// POST JSON {"name":"Mouse","price":20,"stock":5}
// Angular: http.get<Product[]>('http://localhost:5080/api/products')
// Demo local sin persistencia ni autenticación: no desplegar como producción.
```

**Comprueba:** ejecuta el ejemplo, cambia una entrada y explica qué capa responde.

### Ejercicios propuestos
#### 13.1 Diagnóstico CORS

- Reto: Prueba GET desde Postman y Angular; retira temporalmente política en API propia y observa Network/Console. Restáurala.
- Aceptación: Explica diferencia entre bloqueo CORS, 404 y error de red; no desactiva seguridad del navegador.
- Material: HTML compañero, sección 13.1.

#### 13.2 API de clientes .NET

- Reto: Crea GET y POST para clientes, valida nombre/correo y consume desde Angular.
- Aceptación: Postman y Angular funcionan; origen no permitido no recibe autorización CORS.
- Material: HTML compañero, sección 13.2.

## 14. Integración: mini tienda de práctica

Integra todo sin utilizar la base de datos del examen: componentes, navegación, estado, API, formulario y modal. El servicio conserva el contrato, el interceptor autentica y el componente orquesta la interfaz.

**Ejercicio resuelto — preparación:** Usa el proyecto personal de los módulos 11 y 12. Añade image_path a lab_products con política que valide la carpeta propia y que el objeto exista. El ejemplo siguiente es una ampliación del servicio de práctica, no una modificación del examen.

```text
-- En el proyecto de práctica exclusivamente
alter table public.lab_products add column image_path text;
grant insert(image_path) on public.lab_products to authenticated;
create policy lab_image_metadata on storage.objects for select to authenticated
using(bucket_id='lab-images' and (storage.foldername(name))[1]=(select auth.uid())::text);
alter policy lab_insert on public.lab_products with check (
 owner_id=(select auth.uid()) and (image_path is null or (
 split_part(image_path,'/',1)=(select auth.uid())::text and exists(
 select 1 from storage.objects o where o.bucket_id='lab-images' and o.name=lab_products.image_path))));
// Esquema del flujo en servicio Angular después de configurar interceptor:
// imports: HttpClient, inject, Injectable, switchMap de rxjs; Product y NewProduct del lab.
import { Injectable, inject } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { switchMap } from 'rxjs';
import { Product, NewProduct } from './products';
@Injectable({providedIn:'root'})
export class UploadProductService {
 private http=inject(HttpClient); private base='https://TU-PROYECTO.supabase.co';
 create(data:NewProduct, file:File, userId:string){
 const ext:Record<string,string>={'image/png':'png','image/jpeg':'jpg','image/webp':'webp'};
 if(!ext[file.type] || file.size>5*1024*1024) throw new Error('Archivo inválido');
 const path=`${userId}/${crypto.randomUUID()}.${ext[file.type]}`;
 return this.http.post(this.base+'/storage/v1/object/lab-images/'+path,file,{headers:{'Content-Type':file.type,'x-upsert':'false'}}).pipe(
 switchMap(()=>this.http.post<(Product & {image_path:string})[]>(this.base+'/rest/v1/lab_products',{...data,image_path:path},{headers:{Prefer:'return=representation'}})));
 }
}
// Obtener userId de la sesión autenticada, no del formulario. Si POST final falla, reutilizar la ruta
// ya subida en lugar de repetir la carga; el ejemplo enseña el camino exitoso, no recuperación completa.
```

**Comprueba:** ejecuta el ejemplo, cambia una entrada y explica qué capa responde.

### Ejercicios propuestos
#### 14.1 Mini tienda integral

- Reto: Crea layout, tarjetas, detalle, filtro, modal genérico, formulario reactivo, vista previa e integración de imagen. Usa un proyecto personal.
- Aceptación: Prueba login, GET, subida, POST y recarga; errores visibles y sin credenciales en repositorio.
- Material: HTML compañero, sección 14.1.

#### 14.2 Reto de explicación técnica

- Reto: Dibuja el flujo y explica con Network qué capa agrega cada dato. Documenta la petición, respuesta y errores.
- Aceptación: Puede explicar cada paso sin leer código; prueba otro usuario y comprueba aislamiento.
- Material: HTML compañero, sección 14.2.

## Documentación oficial

- [Angular CLI](https://angular.dev/tools/cli)
- [Compatibilidad Angular](https://angular.dev/reference/versions)
- [Componentes](https://angular.dev/guide/components)
- [Inputs](https://angular.dev/guide/components/inputs)
- [Outputs](https://angular.dev/guide/components/outputs)
- [Router](https://angular.dev/guide/routing)
- [Formularios](https://angular.dev/guide/forms)
- [Signals](https://angular.dev/guide/signals)
- [HTTP](https://angular.dev/guide/http)
- [Interceptores](https://angular.dev/guide/http/interceptors)
- [Proyección](https://angular.dev/guide/components/content-projection)
- [Postman](https://learning.postman.com/docs/use/send-requests/create-requests/parameters/)
- [Supabase REST](https://supabase.com/docs/guides/api)
- [RLS](https://supabase.com/docs/guides/database/postgres/row-level-security)
- [Storage](https://supabase.com/docs/guides/storage/uploads/standard-uploads)
- [Storage permisos](https://supabase.com/docs/guides/storage/security/access-control)
- [ASP.NET Core CORS](https://learn.microsoft.com/en-us/aspnet/core/security/cors?view=aspnetcore-10.0)

## CSS compartido para las propuestas

```css
*{box-sizing:border-box}html{scroll-behavior:smooth}body{margin:0;background:#f2f5f8;color:#16283b;font:15px/1.6 system-ui,-apple-system,"Segoe UI",sans-serif}a{color:#176b82}button,input,select,textarea{font:inherit}button{background:#12334d;color:white;border:0;border-radius:7px;padding:9px 15px;cursor:pointer}input,select,textarea{border:1px solid #cbd6df;background:white;border-radius:7px;padding:10px;width:100%;color:#16283b}input[type=checkbox]{width:auto}label{display:block;margin:8px 0;font-size:13px;font-weight:600}label input,label select,label textarea{display:block;margin-top:5px}label input[type=checkbox]{display:inline}h1,h2,h3,p{margin-top:0}h3{font-size:16px;margin-bottom:8px}.card,form,.dialog{background:white;border:1px solid #d9e2e9;border-radius:12px;padding:18px;min-width:0}.card p:last-child{margin-bottom:0}.badge{display:inline-block;border-radius:5px;padding:3px 9px;color:#08735c;background:#e3f7ef;font-size:12px}.metric{font-size:26px;font-weight:700}.actions,.toolbar,.nav,.flow{display:flex;gap:10px;align-items:center;flex-wrap:wrap}.toolbar input{flex:1;min-width:150px}.toolbar select{width:auto}.split,.cards{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:14px}.notice{background:#e9f2f8;border-radius:8px;padding:10px;color:#37546c;margin:12px 0}.placeholder{display:grid;place-items:center;min-height:120px;background:#e3eaf0;border-radius:8px;color:#61758b;margin-bottom:12px}.dialog header{display:flex;justify-content:space-between;align-items:center}.upload{border:1px dashed #9cabb9;padding:15px;border-radius:9px}.flow span{border:1px solid #bcd1da;border-radius:6px;padding:8px}.flow span:not(:last-child)::after{content:" →"}table{border-collapse:collapse;width:100%}th,td{text-align:left;padding:10px;border-bottom:1px solid #e0e7ee}pre{background:#132c42;color:#e8f1f6;padding:14px;border-radius:8px;white-space:pre-wrap;overflow-wrap:anywhere;font:12px/1.65 ui-monospace,Consolas,monospace}@media(max-width:640px){.split,.cards{grid-template-columns:1fr}}
```
